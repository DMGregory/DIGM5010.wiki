[View the CodePen here](https://codepen.io/DMGregory/pen/JjJOvgr).

I was taken by Valentino Braitenberg's description of vehicles in such **modular** terms - that you, as a stand in for reproduction and genetic mutation, could conceptually sit with a kit of spare sensors, wheels, etc., and snap-together an endless variety of these vehicles with distinct characteristics, from a set of **easily understood** and **interchangeable parts**.

I wanted to structure my JavaScript implementation of these vehicles in a similar way - where rather than hard-coding a movement function for a "Vehicle 2a" behaviour, and writing new functions for every new vehicle type, I could set up a kit of modular pieces that could be **easily assembled** into any vehicle. I also took this as an opportunity to familiarize myself with [ES6 Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes), which let me implement this in a way that was more familiar to me from languages like C#.

I took an object-oriented approach, with a base class `Attachment` from which I could derive various `Wheel` and `Sensor` specializations. Each attachment would have a position in the vehicle's local coordinates, an orientation (used for wheel forces and also drawing the connecting wires), an array of inputs (other attachments that influence this one), and a sequence of values representing the activation level of the attachment (eg. degree of stimulus detected by a sensor, or speed of turning of a wheel).

I use a sequence of values to implement the delays discussed under the "Vehicle 5" chapter. Each attachment reads values from its inputs that are slightly older than the latest value, so signals take multiple frames to cascade through the network, enabling a kind of memory in the system. For convenience I use a 2-step ping-pong sequence. My global `world` object has a `tick` property that alternates each frame between 0 "tick" and 1 "tock". On `tick === 0` frames, all attachments read from `input.attachment.values[1]` and update their latest state into `this.values[0]`, and vice-versa on `tick === 1` frames. This double-buffering is convenient in that I can update them in any arbitrary order and still get consistent results, and can support cycles where many attachments read from one another in a loop.

After the vehicle has moved for the frame, it iterates over all of its attachments and calls `attachment.update(this)`.
- The base `Attachment` class uses this to update its new value using the sum of values from its inputs, if any. This way it can serve as an **intermediate layer "neuron" **in larger constructs (though to do this job well I'll still need to add support for a non-linear activation function)
- The `Wheel` class derives from this, performs the base update step to get a new speed value for the wheel, and applies that speed as an **acceleration and torque** to its parent vehicle to be integrated on the next physics step.
- `Sensor` classes use the vehicle's current transformation to compute their position in world space and total up the **total stimulus** at that point from all sources of that stimulus stored in the global `world` object, and set their new value to that sum.

Sensors and input attachments can also take a sensitivity coefficient, to create excitatory (+) or inhibitory (-) relationships or tune the severity of the reaction. An input with no attachment is added as a constant, to allow for expressions like `wheelSpeed = 1 - sensorStimulus`.

Each of these attachments also has a drawing function, responsible for drawing a distinct shape on the robot to identify the module ( circular arc for light sensors, skinny rectangles for wheels, pointy V shapes for scent sensors...), and also for drawing connecting wires to each of the attachment's inputs, consistent with the diagrams in Braitenberg's work.

I added a function to the `Vehicle` class to add a new attachment and return that attachment, and functions to the `Attachment` class to connect a new input or constant value and return the original attachment, so that the calls can be chained to wire-up the vehicle parts concisely:

    static makeVehicle2a(x, y, angle) {
        let vehicle = new Vehicle(x, y, 20, 40);
        vehicle.angle = angle;

        // Add a wheel on the right side, wired to a light sensor on the right side.
        vehicle
          .attach(new Wheel(10, -15, 0))
          .connect(vehicle.attach(new LightSensor(10, 25)), 1.0);   
    
        // Add a wheel on the left side, wired to a light sensor on the left side.
        // (The negative sensitivity is because this wheel is turned the opposite way)
        vehicle
          .attach(new Wheel(-10, -15, Math.PI))
          .connect(vehicle.attach(new LightSensor(-10, 25)), -1.0);
    
         return vehicle;
    }

A future development could procedurally decide which modules to add/connect in what topology according to some mutable "genome", to simulate the kind of mechanical evolution as Braitenberg's thought experiment.

I've already had some fun building on this foundation. I found I could create an `Emitter` class derived from the `Attachment`, that puts its value out into the world as a **new stimulus source**.

I've tested this out with a vehicle I've nicknamed "Rudolph" for its glowing nose. It's a type-2b-style vehicle that drives toward sources of "scent" stimulus, and emits light proportional to the amount of scent it detects. This leads to "predation"-like reactions, where a light-seeking 2b vehicle can detect Rudolph "feeding" and is driven to pursue and "pounce" on it.

![Animated gif showing Rudolph and a light-seeking Vehicle 2b](https://github.com/DMGregory/DIGM5010/blob/main/Week1/runrunrudolph.gif?raw=true)

> Rudolph (with the pointy antlers and * emitter near his nose) drives through a cloud of scent (green), and is chased by a light-seeking 2b vehicle before escaping past the map's wrap-around threshold.

    let rudolph = new Vehicle(
      Math.random() * canvas.width,
      Math.random() * canvas.height,
      20,
      40
    );
    rudolph.angle = Math.random() * Math.PI * 2;

    let l = rudolph.attach(new ScentSensor(-10, 25));
    let r = rudolph.attach(new ScentSensor(10, 25));
    rudolph.attach(new Wheel(-10, -15, Math.PI)).connect(r, -1);
    rudolph.attach(new Wheel(10, -15, 0)).connect(l, 1);

    rudolph
      .attach(new Emitter(0, 10, world.lightSources))
      .connect(r, 0.5)
      .connect(l, 0.5);


