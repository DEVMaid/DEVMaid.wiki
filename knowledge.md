Welcome to the DEVMaid wiki!

### 1) Encountering the "Algorithm negotiation fail" error  - When you run the build/tests if you see something like these: 
<pre>
[info] RemoteFileTest:
[info] - test constructing a remote file with basic functionalities like listFiles() and find() *** FAILED ***
[info]   java.io.IOException: com.jcraft.jsch.JSchException: **Algorithm negotiation fail**
[info]   at com.jcabi.ssh.SSH.session(SSH.java:279)
[info]   at com.jcabi.ssh.SSH.exec(SSH.java:219)
[info]   at com.jcabi.ssh.Shell$Plain.exec(Shell.java:172)
[info]   at com.devmaid.common.file.ssh.RichSshClient.exec(RichSshClient.scala:127)
[info]   at com.devmaid.common.file.ssh.SshManager._exec(SshManager.scala:133)
[info]   at com.devmaid.common.file.ssh.SshManager.find(SshManager.scala:112)
</pre>

Solutions: Add this 

> KexAlgorithms curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha1,diffie-hellman-group1-sha1

to the server sshd_config file and restart the server

http://stackoverflow.com/questions/26424621/algorithm-negotiation-fail-ssh-in-jenkins