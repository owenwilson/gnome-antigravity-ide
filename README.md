# gnome antigravity-ide

- This installation is for version 2.0. Always check Google's official documentation,
this repository is a personal note on the configuration of my own installation

- I'm only showing the installation I set up for a linux operating system with gnome

## dependencies

```sh
sudo dnf install -y ImageMagick
```

## install antigravity ide

- please check out [the download antigravity page](https://antigravity.google/download)

```sh
sudo mkdir /opt/antigravity/antigravity-ide
sudo tar -xvzf Antigravity-*.tar.gz -C /opt/antigravity/antigravity-ide
```

- create a symbolic link

```sh
ln -sf /opt/antigravity-ide/antigravity-ide /usr/sbin/antigravity
```

```sh
sudo chmod +x /usr/sbin/antigravity
```

## gnome desktop

- download png file and convert to ico

```sh
magick antigravity-icon.png -resize 256x256 antigravity-icon.ico
```

- create folder and copy files

```sh
sudo mkdir /opt/antigravity/antigravity-ico
sudo cp ./img-files/antigravity-icon.ico /opt/antigravity/antigravity-ico
```

- copy gnome desktop file

```sh
cp ./antigravity.desktop /home/user/.local/share/applications/antigravity.desktop
```

## references

- please check out [the antigravity page](https://antigravity.google/)
- please check out [how to create a .desktop file to show up among my app?](https://discussion.fedoraproject.org/t/how-to-create-a-desktop-file-to-show-up-among-my-apps/128596/3)
