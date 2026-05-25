# Det-Cord

This is a quick iterative piece to generate a minesweeper field for pasting in Discord.

```
docker build -t detcord-static .
docker save -o detcord.tar.gz detcord-static:latest

runs at :3000
```