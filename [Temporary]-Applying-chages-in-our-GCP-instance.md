### Server Info
* ip: `35.185.246.73`

### Loggin in
1. use user `allmeat` when logging in (create SSH key and add it into config in gcp console, in advance) 
```bash
$ ssh -i .ssh/id_rsa_allmeat allmeat@35.185.246.73
```

2. or log in using your personal user account and change user by
```bash
$ su allmeat
```
* pw: you know our password
* go to home directory
```bash
$ cd /home/allmeat
```

3. go to project directory, and make sure you are on the correct branch (i.e. `/master`).
```bash
$ cd connect6/
$ git status
On branch master
Your branch is up to date with 'origin/master'.
```

4. activate virtualenv
```bash
./py3/bin/activate
```