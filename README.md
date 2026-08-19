![version](https://img.shields.io/badge/version-19%2B-5682DF)
![platform](https://img.shields.io/static/v1?label=platform&message=mac-intel%20|%20mac-arm%20|%20win-64&color=blue)
[![license](https://img.shields.io/github/license/miyako/4d-plugin-CFBF)](LICENSE)
![downloads](https://img.shields.io/github/downloads/miyako/4d-plugin-CFBF/total)

# 4d-plugin-CFBF

CFBF parses a [Compound File Binary Format](https://en.wikipedia.org/wiki/Compound_File_Binary_Format) (OLE compound file) — the structured binary container used by classic Microsoft formats such as `.xls`, `.doc`, and `.msg` — using [libgsf](https://github.com/GNOME/libgsf). It walks the file's internal storage/stream tree and gives it back to you as a `TEXT` (JSON) description plus an `ARRAY BLOB` holding every stream's raw bytes.

| Command | Returns | Purpose |
|---|---|---|
| [`CFBF PARSE DATA`](#cfbf-parse-data) | — | Parses a CFBF/OLE BLOB into a JSON storage tree and a parallel array of raw stream BLOBs. |

**Platforms:** macOS (Intel & Apple Silicon), Windows 64-bit. (Source is gated on `VERSIONMAC`/`VERSIONWIN` only — 4D has no Linux runtime, so this is complete platform coverage, not a gap.)

---

## Requirements & platform notes

- The plugin exposes a single command with **three mandatory parameters and no optional form** — the source reads/writes all three unconditionally on every call.
- **Failures are reported inside the returned JSON, not as a 4D method error.** If `data` isn't a valid CFBF/OLE stream, the command still returns normally: `json` will contain `{"error": "..."}` and `bytes` will be an empty array. Your method won't see a 4D error or an interrupted call — check for the `error` key yourself.
- Declared `threadSafe: true` in the manifest — safe to call from any 4D process, including preemptive processes.

---

## CFBF PARSE DATA

### Syntax

```4d
CFBF PARSE DATA ( data ; json ; bytes )
```

| Parameter | Type | Description |
|---|---|---|
| `data` | BLOB | Mandatory. Raw bytes of a CFBF/OLE compound file. If empty/null, the command returns without touching `json` or `bytes` — clear or check them yourself beforehand rather than relying on them being reset. |
| `json` | TEXT | Mandatory, by reference. Receives the JSON-formatted storage tree (see below). |
| `bytes` | ARRAY BLOB | Mandatory, by reference. Must already be declared (e.g. `ARRAY BLOB($bytes;0)`) before the call. Receives one BLOB element per leaf stream discovered, in discovery order. |
| Result | — | No return value — this command has no return-type token in its declared syntax. All output comes back through `json` and `bytes`. |

### Description

`CFBF PARSE DATA` recursively walks the compound file's directory structure. Every entry — called a **storage** — is either:

- a **node**: has its own nested `storages` array (like a folder), or
- a **leaf**: has `data`, the 1-based index of its raw bytes inside the `bytes` array.

Each storage object has this shape:

| Property | Type | Description |
|---|---|---|
| `name` | string | The storage/stream name as stored in the CFBF file. |
| `size` | integer | Byte size of the stream. `0` for a node (directory) storage. |
| `local_date` / `local_time` | string / integer | Modification timestamp in local time, if the entry has one. `local_time` is milliseconds since midnight. |
| `utc_date` / `utc_time` | string / integer | Same timestamp in UTC. |
| `storages` | array | Present on node entries only — nested storage objects. |
| `data` | integer | Present on leaf entries only — 1-based index into `bytes`. **`0` means no bytes were stored for this leaf** (a genuinely zero-length stream, or — see the note below — a stream skipped for exceeding a safety limit); 4D arrays are 1-based, so `0` is never a real element. |

Some storages carry a timestamp and their own `storages`/leaf data (they're both a node *and* have modtime fields) — the shape above isn't strictly node-or-leaf, it's "has `storages`" vs. "has `data`"; check for whichever key is present rather than assuming one implies the absence of the other.

**Note on this reviewed build specifically:** as part of a recent code-review pass on this plugin's source, two safety limits were added that weren't present before: a single stream larger than 1GB is now skipped (its node gets an `error` key instead of `data`) rather than attempting a potentially huge allocation, and storage nesting deeper than 32 levels is capped the same way (only that subtree is affected; parsing continues elsewhere in the tree). These behaviors are true of the *fixed* source once it's rebuilt — they may not be present in whatever compiled binary you currently have installed. Neither condition raises a 4D error; both are visible only via an `error` key on the specific affected node.

### Example

From the plugin's own README:

```4d
$path:=System folder(Desktop)+"sample.msg"

C_BLOB($data)
DOCUMENT TO BLOB($path;$data)

C_TEXT($json)
ARRAY BLOB($bytes;0)

CFBF PARSE DATA ($data;$json;$bytes)
```

Checking for a parse-level failure before doing anything else with the result:

```4d
C_BLOB($data)
DOCUMENT TO BLOB(Select document(""); $data)

C_TEXT($json)
ARRAY BLOB($bytes;0)

CFBF PARSE DATA ($data;$json;$bytes)

C_OBJECT($result)
JSON Parse($json;$result)

If ($result.error#Null)
	ALERT("CFBF parse failed: "+String($result.error))
Else
	 // walk $result.storages — see the worked example below
End if 
```

---

## Worked example — recursively walking the storage tree

The plugin's own result shape is a tree (nodes hold `storages`, leaves hold `data`), so any real use of it needs a recursive project method rather than a single flat loop. This isn't a plugin command — it's example glue code you'd write and keep in your own project.

**`CFBF_Walk_Storages ( storages ; bytes ; depth )`** — recurses over a `storages` collection, printing each entry's path and, for leaves, its byte size from the actual BLOB.

```4d
 //  Project method: CFBF_Walk_Storages
 //  Recursively lists every entry in a "storages" collection returned by CFBF PARSE DATA.
 //  $1 : Collection  - a "storages" array (or sub-array) from the parsed JSON
 //  $2 : Array BLOB  - the "bytes" array returned by CFBF PARSE DATA
 //  $3 : Longint     - current nesting depth, pass 0 on the initial call

C_COLLECTION($storages)
C_LONGINT($depth)
C_OBJECT($entry)
C_LONGINT($i)

$storages:=$1
$depth:=$3

For ($i;0;$storages.length-1)
	$entry:=$storages[$i]
	
	Case of 
		: ($entry.storages#Null)  // node: has nested storages
			ALERT(Repeat string("  ";$depth)+$entry.name+" (folder)")
			CFBF_Walk_Storages($entry.storages;$2;$depth+1)
			
		: ($entry.data#Null) & ($entry.data>0)  // leaf with real data
			ALERT(Repeat string("  ";$depth)+$entry.name+" — "+String(BLOB size($2{$entry.data}))+" bytes")
			
		Else  // leaf with data:0 — zero-length, or skipped (check $entry.error)
			ALERT(Repeat string("  ";$depth)+$entry.name+" — no data"+(Choose real($entry.error=Null;"";": "+String($entry.error))))
			
	End case 
End for 
```

Chained with the earlier example:

```4d
CFBF_Walk_Storages($result.storages;$bytes;0)
```

*(This example relies on standard 4D object/collection dot-notation and `Choose real`; the exact null-handling behavior of dot-notation on a missing property can vary slightly between 4D versions — confirm against your Language Reference if you're on an older release.)*

---

## Error handling & troubleshooting

- **A failed parse is not a 4D error.** An invalid or non-CFBF `data` BLOB produces a normal return with `json` containing `{"error": "..."}` and an empty `bytes` array — check for the `error` key rather than relying on `ON ERR CALL` or a method interrupt.
- **An empty/null `data` parameter is a silent no-op.** `json` and `bytes` are left untouched, not reset to empty — initialize them yourself before the call if you need a known baseline.
- **`"data": 0` means "no bytes," not "the first element."** 4D arrays are 1-based, so a real stream is always at index 1 or higher.
- **(Once this reviewed source is rebuilt) very large single streams and very deeply nested storages are now bounded, not unbounded.** A stream over 1GB, or nesting past 32 levels, surfaces as an `error` key on that specific node instead of risking a large allocation or a stack overflow on a malformed/malicious file. This is a change from the previously-reviewed source — it applies once the fixed code is compiled and installed, not necessarily to a binary you already have.
- **(Windows-specific, internal)** the plugin's native code intentionally leaks a small per-timestamp allocation on Windows (documented in its own source as a workaround for a heap-corruption issue when freeing it). This doesn't affect `json`/`bytes` correctness and isn't visible from 4D — worth knowing only if you're profiling the plugin's native memory behavior over a very long-running process parsing many files.
- **Thread safety:** the command is declared `threadSafe`, so it's safe to call from preemptive processes without your own locking.

---

## Quick reference

```4d
C_BLOB($data)
DOCUMENT TO BLOB($path;$data)

C_TEXT($json)
ARRAY BLOB($bytes;0)
CFBF PARSE DATA ($data;$json;$bytes)

C_OBJECT($result)
JSON Parse($json;$result)

If ($result.error=Null)
	CFBF_Walk_Storages($result.storages;$bytes;0)
Else
	ALERT(String($result.error))
End if 
```
