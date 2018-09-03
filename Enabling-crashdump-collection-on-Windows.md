Starting with Windows Vista, Windows can collect program crashdumps (coredumps) locally.

This can be used to help developers diagnose problems with crashing or unresponsive Slic3r.

To enable this feature and collect a crashdump, following these steps:

1. Download [this registry file](https://gist.githubusercontent.com/vojtechkral/d09c8dd1f8942f25a40f5e554e6c2218/raw/12f061e9da322e64b8d97dac07f97a941ff72ebf/crashdump-local.reg) which enables crashdump collection, open it, and confirm adding it to the registry
 (Note: This requires admin privileges)
1. Run Slic3r and trigger or wait for a crash
1. If a dialog regarding crash reporting pops up, wait for it to finish and then close it
1. Open the crashdump folder. This is typically `%LOCALAPPDATA%\CrashDumps` (you can paste this path into the file browser location line)
1. There should be a crashdump file present in the directory. If there are several, pick the one with the most recent modification time
1. Please share this file with the developers

Note that this enables system-wide collection of crashdumps, which may consume some disk space when Slic3r as well as other applications crash. To revert this, you can use [this registry file](https://gist.githubusercontent.com/vojtechkral/d09c8dd1f8942f25a40f5e554e6c2218/raw/12f061e9da322e64b8d97dac07f97a941ff72ebf/crashdump-local-revert.reg) to restore the default settings (crashdump collection disabled) and you may also delete the files in the crashdump folder.
