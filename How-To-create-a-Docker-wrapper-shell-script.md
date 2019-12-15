## Helpers

Two example wrappers and some scripts are there for ease of usage, one to run
the containerized ``arduino-cli`` and another to get a shell:
```sh

  ln -s $PWD/exec.sh /bin/arduino
  ln -s $PWD/run.sh /bin/arduino-shell
```
(use whatever scriptname-alias that suits)

Then, to initialize, e.g.:
```sh

  mkdir -vp /srv/project-local/arduino-docs /srv/docker-volumes-local/arduino/tools
  arduino core update-index
  arduino core install arduino:avr
```

I prefer to manage libraries by hand with GIT submodules.

To test the toolchain:
```sh

  mkdir -vp Blink
  curl -sSf \
    https://raw.githubusercontent.com/arduino/Arduino/master/build/shared/examples/01.Basics/Blink/Blink.ino \
    -o Blink/Blink.ino

  arduino compile -b arduino:avr:pro Blink
  arduino upload -p /dev/ttyUSB0 -b arduino:avr:pro Blink
```
