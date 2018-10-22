### Intro

The Bunny Library is a video game library designed to be simple and pedagogic, while still being powerful for the most interested. Its first purpose is educative as it is designed to work with an associated school program that teach graphics as much as the C language.

Its online documentation is splitted into learning rings that hide features accordingly to the configured user level for this purpose. http://hangedbunnystudio.com/sub/liblapin/

The Bunny Library is based over SFML and use several other optional libraries. It only handles natively 32bits graphics.

### Modules

The Bunny Library bring modules that carry specific features. Here is the complete list, without any regards to the user level.

- Allocator : bring a specific *alloc/free function family that allow restricting and monitoring allocations.
- Asynclock: bring planified function calls synchronous with the event loop (but asynchronous in feels)
- Buffer: bring a base structure for all graphic buffers. Bring also a variant like union to be used inside buffer to contains anything you want.
- Camera: Bring webcam and headtracking functionalities. (require OpenCV)
- Collide: Bring random shape collision detection.
- Color: Bring color constants and color macros to compose or decompose colors. Also bring a union to represent a color.
- Configuration: Bring data tree browsing functions and various parsers (INI, JSON, XML, LUA data, DABSIC, CSV, LISP). Also contains a programming language (DABSIC).
- Container: Bring data containers. (astack [a stack fully on stack], bitfield, list, map, pool [a fixed size collection with fast insertion, fast deletion and fast full browsing], queue, stack, vector)
- Context: A collection of event handlers and libraries that can be anything and all structures to define new ones.
- Error: functions to activate, deactivate logs or filter them, to retrieve error messages and codes.
- Events: setters for event callbacks and main time-locked loop.
- FixedPoint: fixed point arithmetic tools.
- Graphics: Basic drawing types and functions: pixels, lines, polygon, geometry, square, circle, GPU pictures, CPU pictures.
- Hardware: Module for the Velleman VM110N board control. (require libusb)
- Hash: Bring weak hashes functions.
- History: Functions and structures to store datas at specific time and edit the chronology. (For online games)
- Misc: Anything: Load, save a file. Base64. String split, useful macros. Stuff.
- Monitor: Add variables addresses and print them when required. A runtime debugger-free debugging tool that can be embedded.
- Network: An easy TCP server and client that can be integrated to the event loop.
- Parsing: parsing tools.
- Placement: Structure and macros to represent element in space.
- Plugin: Load dynamic libraries, retrieve symbols, automatically links specifically structured libraries to the configuration data tree.
- Security: Bring weak ciphering functions. To use to cipher unimportant stuff like game ressources.
- Shader: Bring shader functions and predefined shaders and configuration functions. (Color spreading shader, normal map shader, screen tweaking shader [blur, color shift, etc.])
- Sound: Bring sound effects and music functions.
- Sound Manager: Bring a centralized volume and effects manager.
- Sound Sprite: Bring a way to treat musics as sound effects collection and bring a memory efficient fashion to bring a lot of dialogues in a game.
- Sprite: Bring an animated graphic clip with specifics animations described. Bring a "dressed sprite", that means a combination of several sprites into a single one.
- Text: Bring a textbox graphic item.
- Threads: Multithreading functions.
- Tilemap: A tilemap  graphic element compatible with Tiled Level Editor configuration format.
- Unix: Some specific to unix funtions (a better popen)
- Window: Bring the Window object and screen specific functions.

### Contexts

Here is the list of existing contexts:

- Splash: The Hanged Bunny Studio splash screen. It can be used to learn how to create contexts.
- Loading: A loading screen that can be customized.

Here is the list of currently being programmed contexts:
- Dressing: A dressing game like context. (Contains actually several contexts: Clothe closet screen, Dressing screen)
- Depth: A tilemap based context that mix raytraced shadows, normal map and parralax to create an impressive 3D feeling.

The wishlist:
- GUI: A gui context that bring several GUI objects (that can be customized)
- FileFinder: Based on GUI, a context that present to the user his file system to let him choose a file.
