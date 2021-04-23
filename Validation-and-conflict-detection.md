F2 tries to prevent common renaming problems by analysing the target destinations for conflicts and other potential problems. The following problems are detected automatically for each renaming operation:

* Overwriting a newly renamed path.
* Target destination contains forbidden characters (varies based on the operating system).
* Target destination already exists on the file system.
* Target name exceeds the maximum allowed length (260 characters in windows, and 255 bytes on Linux and macOS).
* Target destination is empty.

When a problem is discovered, the renaming operation fails and all the problematic items are listed out for inspection. The renaming operation cannot proceed unless the errors are fixed.

## Auto fixing conflicts

Fixing each conflict manually can be tedious and time consuming, so F2 provides a way to automatically fix all conflicts. All you need to do is append the `--fix-conflicts` or `-F` flag.