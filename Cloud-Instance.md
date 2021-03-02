You can connect to the instance using SSH connection OR using the shell in a browser we have installed for you. In the first case, you will need a CLI terminal like iTerm or Putty, in the second one you need only a browser.

In both cases, you will need username and password:

```yaml
Username: ec2-user
password: datastax
```

## SSH Connection

`ssh ec2-user@<YOURADDRESS>`

## Web-Based Connection

Just open the <YOURADDRESS> in a browser and open the first link!

![home-shell](https://github.com/DataStax-Academy/kubecon2020/blob/main//Images/home-shell.png)

## Test

To check if it's all set, execute the command `kubectl get nodes`. If you have the output similar to this, you are good to go.

![image](https://user-images.githubusercontent.com/1742301/109701499-5e73fa00-7b93-11eb-9122-32f270cf3b3e.png)

## Next Step

Ready? Good job, let's move on! Proceed to the [Step I](https://github.com/datastaxdevs/k8ssandra-workshop/wiki/Setting-Up-Cassandra)