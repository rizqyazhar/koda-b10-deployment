# Minitask Deployment

## Scenario

- Users:
  1. koda
  2. dako

- Group:
  devteam (both users are here)

- The project directory is /srv/projectX

## Task

### 1. Initial setup (create users, group and directory based on scenario)

- Create group: devteam

```sh
$ sudo addgroup devteam
```

![add group devteam](/img/addgroup.png)

- Create user: koda, dako

```sh
$ sudo adduser koda

$ sudo adduser dako
```

![add user 1](/img/adduser1.png)

![add user 2](/img/adduser2.png)

- Move both users to group devteam

```sh
$ sudo usermod -aG devteam koda

$ sudo usermod -aG devteam dako
```

![move to devteam](/img/movetodevteam.png)

- Create project directory projectX in /srv/projectX

```sh
& sudo mkdir projectX
```

![mkdir projectX](/img/mkdir-projectX-1.png)

### 2. Make koda the owner and devteam the group owner of /srv/projectX

```sh
$ sudo chown koda:devteam projectX
```

![chown](/img/chown-user-group.png)

### 3. Restricting access

a. Ensure that:

- Owner: full access
- Group: read and execute
- Others: no access

b. Use numeric/absolute mode

```sh
$ chmod 750 projectX
```

![restrict access](/img/task3.png)

### 4. Create following structure

- Enter a projectX directory

```sh
$ cd projectX
```

- Create file README.md

```sh
$ touch README.md
```

- Create folder and file: src and app.sh in (/src/app.sh)

```sh
$ mkdir src

$ cd src

$ touch app.sh
```

![task4-1](/img/task4-1.png)

- Create folder and file: data and input.txt in (/data/input.txt)

```sh
$ mkdir data

$ cd data

$ touch input.txt
```

![task4-2](/img/task4-2.png)

### 5. Fixing permissions

a. The script app.sh must:

- Be executable by owner and group
- Not executable by others

b. Use symbolic mode to modify permissions

```sh
$ chmod u=x,g=x,o-r app.sh
```

![task5](/img/task5.png)

### 6. Protecting sensitive data

Set permissions to data/input.txt so that:

Only the owner can read and write, so no one else has any access

```sh
$ chmod 600 input.txt
```

![task6](/img/task6.png)

### 7. Allow group collaboration

a. All member devteam should:

- Be able to read and write files in src
- Be able to access the directory

b. Apply permissions recursively to the src directory

change owner group of /src/ to devteam

```sh
$ chown -R :devteam src
```

![task7](/img/task7-1.png)

### 8. Change ownership to project

The project now is maintained by a team, the ownership of all files and directories under srv/projectX so that the owner is koda and the group is devteam. Use a single a command

```sh
chown -R koda:devteam projectX
```

![task 8](/img/task8.png)

### 9. Prevent accidental deletion to files inside projectX, it can't be deleted by users outside devteam but members of devteam can still create and delete files

```sh
$ chmod o=r,u=rw,g=rw README.md

$ chmod o=r,u=rw,g=rw input.txt

$ chmod o=r,u=rw,g=rw app.sh
```

![task 9](/img/task9.png)

### 10. Make README read only using absolute permission

be readable by everyone, writable only by the owner, not executable by anyone

```sh
$ chmod 644 README.md
```

![task 10](/img/task10.png)

### 11. Transfer all ownership to dako and group remains devteam

```sh
$ sudo chown -R dako projectX
```

![task 11](/img/task11.png)
