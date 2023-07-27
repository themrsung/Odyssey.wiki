# Odyssey
Welcome to the Odyssey wiki!

Odyssey is a 3D game engine designed to be as modular as possible.

## Releases
The current version is `1.0-SNAPSHOT`. (currently in development)

## Getting Started
This section is written for novice developers who are new to Java, or game development in general.
Advanced developers can skip to [Advanced Setup](https://github.com/themrsung/Odyssey/wiki#advanced-setup)
for a brief version of this.

## Advanced Setup
This section is written for advanced developers who just want to get started.

Odyssey has a static architecture, and most primary modules are contained within the main class [Odyssey](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/Odyssey.java).

The engine can be started by calling `Odyssey#start()`, and can be stopped by calling `Odyssey#stop()`.

    public class MyGame {
        public static void main(Stirng[] args) {
            // Do all your setup
            Odyssey.start();
        }
       
        public void whenIWantToStop() {
            // Do all your stuff
            Odyssey.stop();
        }
    }

Module instances can be obtained by the static getter methods in `Odyssey`.

Since all modules are independent, you can also create your own main class with only the modules you want to include.

Happy hacking!

Feel free to contact me if anything goes wrong, or there's a bug in my code.
- Email: themrsung@gmail.com
- Discord: themrsung