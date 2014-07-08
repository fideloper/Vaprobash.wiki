### NFS Doesn't work.

Some people have had to change NFS to version 2 when on OS Mavericks on older versions of Vagrant (`~1.3.5`). Updating to Vagrant `1.4.1+` should fix this issue.

If you have issue with NFS, please create a new issue and describe the conditions and its behavior.

### Windows - Long node_modules path

From [#183](https://github.com/fideloper/Vaprobash/issues/183), there's an issue of long node_modules file path which causes issues on Windows. As per the fix mentioned there, you can [run this shell script to alleviate the issue](https://github.com/ericprieto/vagrant_wnmf).