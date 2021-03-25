## Hadoop Installation on Virtual box
### Step 1: Installing Virtual box
1. Go to [VirtualBox.org](https://www.virtualbox.org).
2. Download the latest version of virtual box by clicking download button ![Download Button](https://github.com/kaushikdas/resources/blob/master/dldVboxBtnImg.png)

(at the time of writing this page the version available is 6.1.4)

3. After downloading, install the virtual box by clicking the downloaded exe file and selecting the _default options_.
### Step 2: Downloading Hortonworks Sandbox
1. Go to [Cloudera Downloads](https://www.cloudera.com/downloads.html)
2. Find the **Hortonworks Sandbox** link and click **Download the Hortonworks Sandbox**
3. Click on **Download Now** button available under **Hortonworks HDP**
4. Choose **Virtualbox** type of installation and click **Let's Go!** button
5. Fill the form, accept terms and click **Submit** button
6. Select and download **2.5.0** from **Older Versions** (_because of its less memory requirements_) to download 2.5.0 version of Hortonworks Sandbox environment (a `.ova` file)

## Interacting with Hortonworks Sandbox

Launch the sandbox virtual machine using *Oracle VM Virtualbox* and then connect to the sandbox using an SSH terminal:

```shell
$ ssh maria_dev@127.0.0.1 -p 2222 # connect using Git Bash in Win 10
```

Alternatively we can connect using (say) PuTTY. Password for the username `maria_dev` is also `maria_dev`.

## Installing software in Hortonworks Sandbox

Software can be installed using `yum`:
```shell
[maria_dev@sandbox ~]$ su
Password:
su: incorrect password
[maria_dev@sandbox ~]$ su
Password:
[root@sandbox maria_dev]# yum install vim
Loaded plugins: fastestmirror, ovl, priorities
Setting up Install Process
Loading mirror speeds from cached hostfile
 * base: mirrors.piconets.webwerks.in
 * epel: mirrors.piconets.webwerks.in
 * extras: mirrors.piconets.webwerks.in
 * updates: mirrors.piconets.webwerks.in
Resolving Dependencies
--> Running transaction check
…
Total download size: 7.8 M
Installed size: 23 M
Is this ok [y/N]: y
Downloading Packages:
…

Complete!
[root@sandbox maria_dev]# exit
exit
[maria_dev@sandbox ~]$
``` 
If below `403 Forbidden` error comes with `yum install`:
```shell
[root@sandbox maria_dev]# yum install vim
Loaded plugins: fastestmirror, ovl, priorities
Setting up Install Process
Determining fastest mirrors
epel/metalink                                                                                                                                                                              | 6.7 kB     00:00
 * base: mirrors.piconets.webwerks.in
 * epel: mirrors.piconets.webwerks.in
 * extras: mirrors.piconets.webwerks.in
 * updates: mirrors.piconets.webwerks.in
AMBARI.2.4.0.0-2.x                                                                                                                                                                         | 2.9 kB     00:00
AMBARI.2.4.0.0-2.x/primary_db                                                                                                                                                              | 8.3 kB     00:00
HDP-2.5                                                                                                                                                                                    | 2.9 kB     00:00
HDP-2.5/primary_db                                                                                                                                                                         |  69 kB     00:00
HDP-UTILS-1.1.0.21                                                                                                                                                                         | 2.9 kB     00:00
HDP-UTILS-1.1.0.21/primary_db                                                                                                                                                              |  36 kB     00:00
base                                                                                                                                                                                       | 3.7 kB     00:00
base/primary_db                                                                                                                                                                            | 4.7 MB     00:00
epel                                                                                                                                                                                       | 5.3 kB     00:00
epel/primary_db                                                                                                                                                                            | 6.1 MB     00:00
extras                                                                                                                                                                                     | 3.4 kB     00:00
extras/primary_db                                                                                                                                                                          |  29 kB     00:00
mysql-connectors-community                                                                                                                                                                 | 2.5 kB     00:00
mysql-connectors-community/primary_db                                                                                                                                                      |  46 kB     00:00
mysql-tools-community                                                                                                                                                                      | 2.5 kB     00:00
mysql-tools-community/primary_db                                                                                                                                                           |  55 kB     00:00
mysql56-community                                                                                                                                                                          | 2.5 kB     00:00
mysql56-community/primary_db                                                                                                                                                               | 286 kB     00:00
puppetlabs-deps                                                                                                                                                                            | 2.5 kB     00:00
puppetlabs-deps/primary_db                                                                                                                                                                 |  12 kB     00:00
puppetlabs-products                                                                                                                                                                        | 2.5 kB     00:00
puppetlabs-products/primary_db                                                                                                                                                             |  85 kB     00:00
http://dev2.hortonworks.com.s3.amazonaws.com/repo/dev/master/utils/repodata/repomd.xml: [Errno 14] PYCURL ERROR 22 - "The requested URL returned error: 403 Forbidden"
Trying other mirror.
To address this issue please refer to the below knowledge base article

https://access.redhat.com/solutions/69319

If above article doesn't help to resolve this issue please open a ticket with Red Hat Support.

Error: Cannot retrieve repository metadata (repomd.xml) for repository: sandbox. Please verify its path and try again
[root@sandbox maria_dev]#
```
please try below solution (https://community.cloudera.com/t5/Support-Questions/sandbx-repo-problem/td-p/196580):
```shell
# cat > /etc/yum.repos.d/sandbox.repo 
[sandbox]
baseurl=http://dev2.hortonworks.com.s3.amazonaws.com/repo/dev/master/utils/
name=Sandbox repository (tutorials)
gpgcheck=0
enabled=0
[Ctrl-D]
#
```
After setting the `enabled=0` in the `/etc/yum.repos.d/sandbox.repo` file perform a `yum clean` and then try the installation again:
```shell
# yum clean all
# yum install vim
```

### Copying files to HDFS
1. Using terminal
    1. Download file from Internet directly to the sandbox:
        ```shell
        [maria_dev@sandbox ~]$ wget http://media.sundog-soft.com/hadoop/ml-100k/u.data
        [maria_dev@sandbox ~]$
        u.data
        ````
    2. Copy the file from local machine downloaded from the Internet to sandbox using `scp`:
        ```shell
        $ scp -P 2222 ~/Downloads/ml-100k.zip maria_dev@127.0.0.1:/home/maria_dev/.
        maria_dev@127.0.0.1's password:
        ml-100k.zip

        [maria_dev@sandbox ~]$ ls
        ml-100k.zip  u.data
        [maria_dev@sandbox ~]$ unzip ml-100k.zip
        Archive:  ml-100k.zip
           creating: ml-100k/
           ...
        ````
        > To download `ml-100k.zip` 
        > 1. Go to `https://grouplens.org/`
        > 2. Go to *datasets*
        > 3. Scroll down and download `ml-100k.zip` from *older datasets* > *MovieLens 100K Dataset*
    3. Copy the file to HDFS:
        ```shell
        # The command to operate on hadoop file system: hadoop fs -xxx
        [maria_dev@sandbox ~]$ hadoop fs -ls # at this stage it is empty
        [maria_dev@sandbox ~]$ hadoop fs -mkdir ml-100k # this will create ml-100k dir
        [maria_dev@sandbox ~]$ hadoop fs -ls
        Found 1 items
        drwxr-xr-x   - maria_dev hdfs          0 2020-02-21 17:10 ml-100k
        [maria_dev@sandbox ~]$ hadoop fs -copyFromLocal u.data ml-100k/u.data # copyFromLocal
        [maria_dev@sandbox ~]$ hadoop fs -ls ml-100k/u.data
        -rw-r--r--   1 maria_dev hdfs    2079229 2020-02-21 17:10 ml-100k/u.data
        ```

## Resetting Ambari admin password

- User command `ambari-admin-password-reset` ad root user

```
[maria_dev@sandbox ~]$ su
Password:
[root@sandbox maria_dev]# ambari-admin-password-reset
Please set the password for admin:
Please retype the password for admin:

The admin password has been set.
Restarting ambari-server to make the password change effective...
...
Waiting for server start....................
Ambari Server 'start' completed successfully.
[root@sandbox maria_dev]# exit
exit
[maria_dev@sandbox ~]$
```