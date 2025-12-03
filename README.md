# Energy Core Collection - Interactive 3D Village Experience

An immersive WebXR experience combining p5.js and A-Frame to create an interactive 3D village with music visualization, character animation, and gamification.

##  Features

###  Core Gameplay
- **Energy Core Collection**: Find and collect 20 energy cores scattered throughout the village
- **Character Control**: Navigate using WASD/Arrow keys or voice commands
- **Score Tracking**: Real-time score display with progress tracking
- **Dynamic Animations**: Animated characters with context-aware movement states

###  Interactive Exhibits
- **Parametric Math Art**: Real-time mathematical curve visualizations
- **Egyptian Desert Scene**: Animated desert landscape with pyramids
- **Orbital Motion**: Physics-based orbital mechanics demonstration
- **Lava Mountain**: Dynamic lava flow and smoke particle effects

###  Audio Systems
- **Music Playback**: Background music with FFT analysis
- **Audio Visualization**: 3D bass sphere and circular waveform displays
- **Sound Effects**: Walking sounds and interaction feedback
- **Proximity-Based Audio**: Music activation near Powerpuff stage

###  Animated Characters
- **Retail Worker**: Player-controlled character with multiple animation states (Idle, Walk, Sprint, Jump)
- **Powerpuff Dynamo**: Animated stage performer
- **Elvis Presley**: Dancing animated model with neon saxophone sign
- **Willie Hologram**: Interactive holographic sprite with proximity detection

### Voice Commands
- **Movement Control**: Voice-activated navigation ("forward", "backward", "left", "right", "stop")
- **Hands-Free Play**: Activate with 'R' key and control character with voice

###  Advanced Features
- **Collision Detection**: Smart object interaction system
- **Proximity Messages**: Contextual information when near points of interest
- **Camera Follow**: Dynamic camera that tracks player movement
- **Responsive UI**: Position tracking, score overlay, and help system

## Controls

### Keyboard Controls
- **WASD** or **Arrow Keys**: Move character
- **E**: Pick up/drop nearby objects
- **P**: Toggle music (when near Powerpuff)
- **M**: Mute/unmute audio
- **V**: Toggle audio visualizer visibility
- **H**: Open/close help menu
- **C**: Open/close credits
- **R**: Activate/deactivate voice commands

### Voice Commands
1. Press **R** to activate voice recognition
2. Say commands: "forward", "backward", "left", "right", "stop"
3. Character moves continuously until "stop" is spoken

## Technologies Used

- **A-Frame**: WebXR framework for 3D scene management
- **p5.js**: Creative coding for canvas-based visualizations
- **Three.js**: 3D graphics rendering (via A-Frame)
- **Web Audio API**: Audio analysis and FFT visualization
- **Web Speech API**: Voice command recognition


## Game Objective

Explore the virtual village and collect all 20 energy cores while enjoying:
- Mathematical art demonstrations
- Animated character performances
- Music visualization effects
- Interactive holographic displays

Collect all cores to complete the experience!

## Credits

### 3D Models
- Village Scene, Retail Worker, Powerpuff Dynamo, Elvis Model, Hologram Projector
- Frame models and decorative elements
- Attribution details available in-app (Press 'C')

### Audio
- Background music and sound effects
- FFT-based real-time audio analysis

### Code & Design
- Built with p5.js creative coding library
- A-Frame WebXR framework
- Custom sprite animation system
- Procedural mathematical visualizations

## Browser Requirements

- **Modern browser** with WebGL support 
- **Audio permissions** for music playback
- **Microphone permissions** for voice commands (optional)
- **Desktop/VR headset** - Optimized for desktop, VR-ready via WebXR no action added

##Mobile Support

- Touch controls may not work. work in prorgress
- Responsive UI for different screen sizes
- Voice commands may vary by mobile browser support

---

## Why 3D Over Images or Video?

### Immersive Exploration
- **Freedom of Movement**: Unlike a video or static images, users control their own perspective and exploration path
- **Spatial Understanding**: Navigate a true 3D space with depth perception and spatial relationships
- **Discovery-Based Learning**: Find energy cores and exhibits at your own pace, creating a personalized experience

### Real-Time Interactivity
- **Live Audio Visualization**: FFT analysis responds in real-time to music - impossible with pre-recorded video
- **Dynamic Animations**: Mathematical visualizations continuously generate unique patterns
- **User Agency**: Your choices (movement, voice commands, music toggle) directly affect the experience

### Multi-Sensory Engagement
- **Proximity-Based Interactions**: Audio, messages, and effects activate based on your location
- **Spatial Audio**: Sound changes based on your position relative to sources
- **Tactile Feedback**: Collect cores, control characters, and manipulate the environment

### Educational Value
- **Active Learning**: Interact with mathematical concepts (parametric curves, orbital mechanics) rather than passively watching
- **Exploration Encourages Retention**: Self-directed discovery leads to better understanding and memory
- **Multiple Perspectives**: View exhibits from any angle, zoom in on details

### Replayability
- **Non-Linear Experience**: Different users take different paths through the village
- **Voice Control Experimentation**: Try different movement patterns and strategies
- **Hidden Details**: Discover new aspects on repeat visits that video viewers would miss

### Technical Advantages
- **WebXR Ready**: Works on VR headsets for full immersion (video requires specialized 360° formats)
- **Scalable**: Add new exhibits, characters, or cores without re-rendering entire scenes
- **Responsive**: Adapts to different screen sizes and devices in ways pre-rendered content cannot
- **Always Live**: Mathematical art and audio visualization are always generating fresh, never-before-seen patterns

**Bottom Line**: A 3D interactive experience transforms passive viewers into active participants, creating engagement and learning opportunities impossible with static or linear media.


