# Function index

Skyrim SE Steam 1.6.1170. All offsets are hexadecimal relative to the loaded SkyrimSE.exe image base. The IDs are from the AE Address Library. A hook site or call site is not necessarily a function entry.

| ID | Entry or site | Role in the investigation |
|---|---|---|
| 34061 | Entry `+5AC880` | [ActiveEffect::Dispel](https://github.com/CharmedBaryon/CommonLibSSE-NG/blob/main/include/RE/A/ActiveEffect.h) receives a true force argument during bulk cleanup. |
| 34511 | Entry `+5C2840` | Walks the MagicTarget active-effect list. Calls 34061 at `+5C2887`. The return address in the trace is `+5C288C`. |
| 37622 | Calls at `+682AB2` and `+682B1E` | Actor cleanup invokes 38754 before 34511. The second call returns to `+682B23`. |
| 38753 | Entry `+6C3560`, hook `+6C3675` | Permanent magic application. The added-spell fix hooks this path. |
| 38754 | Entry `+6C3720`, hook `+6C3851` | Earlier spell cleanup. A trace returning to `+6C37CE` is inside this function, before the hook site. |

[Evidence, controls and reconstructed logic](Engine/Magic/Effect-Persistence.md#engine-findings) · [Research index](README.md)
