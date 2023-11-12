## First commit

```
git init
git add .
git commit -m "First commit"
```

Create ceph_cluster repo on Github UI.

```
git remote add origin https://github.com/toge510/ceph_cluster.git
git push --set-upstream origin master
```

* git remote -v
* git remote remove origin

## Use proxy server

```
git config --global http.proxy http://proxyUsername:proxyPassword@proxy.server.com:port
```

* [Getting Git to work with a proxy server - fails with "Request timed out"](https://stackoverflow.com/questions/783811/getting-git-to-work-with-a-proxy-server-fails-with-request-timed-out)

## Set config (User)

```
git config --global --edit
```
```
[user]
        email = <email>
        name = <username>
```

## Update connection type from https to ssh

* Register ssh public key
* check the current repo url with `git remote -v`
* set repo url with `git remote set-url origin git@github.com:toge510/aws.git`

## [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)