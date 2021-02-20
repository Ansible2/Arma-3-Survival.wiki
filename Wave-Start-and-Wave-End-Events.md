## Relevant Files
* `Functions\Waves\fn_startWave.sqf (BLWK_fnc_startWave)`
* `Functions\Waves\fn_endWave.sqf (BLWK_fnc_endWave)`

## Summary
As of 0.9, there are now scripted eventhandlers for the start and end of wave. This opens opportunities to execute code on a wave's start or end. These are remoteExec'd onto all machines (but not JIP).

## Execution Order
You can review the relevant files above for their exact execution position within the file, but in general, they are the **_last_** item called.