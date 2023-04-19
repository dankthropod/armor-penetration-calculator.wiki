Welcome to the armor-penetration-calculator wiki! Here I will detail how this tank simulation works. This piece of code simulates penetration of a tank shell in armor depending on angle of armor to projectile and the dimensions and density.

Essential components for this simulation are the following classes: `Armor` and `Projectile`. These classes contain the necessary values for the simulation to run.

Example tests are available in `Test.cs` and in the `Tests/` directory. It is quite straightforward to set up, you just need to change the values in `Application.cs`. You can implement this in your code to help calculate angling and penetration depending on the density of materials.