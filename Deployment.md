Deploy Moveer with docker with the following commands

`docker build -t moveer .`

`docker run --restart always -d -e TZ=Europe/Stockholm moveer`