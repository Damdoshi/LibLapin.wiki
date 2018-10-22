### Intro

The Bunny Library is a video game library designed to be simple and pedagogic, while still being powerful for the most interested. Its first purpose is educative as it is designed to work with an associated school program that teach graphics as much as the C language.

Its online documentation is splitted into learning rings that hide features accordingly to the configured user level for this purpose. http://hangedbunnystudio.com/sub/liblapin/

The Bunny Library is based over SFML and use several other optional libraries. It only handles natively 32bits graphics.

### Modules

The Bunny Library bring modules that carry specific features. Here is the complete list, without any regards to the user level.

- [Allocator](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=allocator) : bring a specific *alloc/free function family that allow restricting and monitoring allocations.
- [Asynclock](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=asynclock): bring planified function calls synchronous with the event loop (but asynchronous in feels)
- [Buffer](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=buffer): bring a base structure for all graphic buffers. Bring also a variant like union to be used inside buffer to contains anything you want.
- [Camera](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=camera): Bring webcam and headtracking functionalities. (require OpenCV)
- [Collide](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=collide): Bring random shape collision detection.
- [Color](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=color): Bring color constants and color macros to compose or decompose colors. Also bring a union to represent a color.
- [Configuration](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=configuration): Bring data tree browsing functions and various parsers (INI, JSON, XML, LUA data, DABSIC, CSV, LISP). Also contains a programming language (DABSIC).
- [Container](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=container): Bring data containers. ([astack](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=astack) [a stack fully on stack],[bitfield](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=bitfield), [list](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=list), [map](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=map), [pool](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=pool) [a fixed size collection with fast insertion, fast deletion and fast full browsing], [queue](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=queue), [stack](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=stack), [vector](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=vector))
- [Context](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=context): A collection of event handlers and libraries that can be anything and all structures to define new ones.
- [Error](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=error): functions to activate, deactivate logs or filter them, to retrieve error messages and codes.
- [Events](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=events): setters for event callbacks and main time-locked loop.
- [FixedPoint](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=fixedpoint): fixed point arithmetic tools.
- [Graphics](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=graphics): Basic drawing types and functions: pixels, lines, polygon, geometry, square, circle, GPU pictures, CPU pictures.
- [Hardware](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=hardware): Module for the Velleman VM110N board control. (require libusb)
- [Hash](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=hash): Bring weak hashes functions.
- [History](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=history): Functions and structures to store datas at specific time and edit the chronology. (For online games)
- [Misc](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=misc): Anything: Load, save a file. Base64. String split, useful macros. Stuff.
- [Monitor](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=monitor): Add variables addresses and print them when required. A runtime debugger-free debugging tool that can be embedded.
- [Network](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=network): An easy TCP server and client that can be integrated to the event loop.
- [Parsing](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=parsing): parsing tools.
- [Placement](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=placement): Structure and macros to represent element in space.
- [Plugin](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=plugin): Load dynamic libraries, retrieve symbols, automatically links specifically structured libraries to the configuration data tree. Also bring a runtime function call builder. (require libffcall)
- [Security](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=security): Bring weak ciphering functions. To use to cipher unimportant stuff like game ressources.
- [Shader](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=shader): Bring shader functions and predefined shaders and configuration functions. (Color spreading shader, normal map shader, screen tweaking shader [blur, color shift, etc.])
- [Sound](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=sound): Bring sound effects and music functions.
- [Sound Manager](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=sound_manager): Bring a centralized volume and effects manager.
- [Sound Sprite](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=sound_sprite): Bring a way to treat musics as sound effects collection and bring a memory efficient fashion to bring a lot of dialogues in a game.
- [Sprite](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=sprite): Bring an animated graphic clip with specifics animations described. Bring a "dressed sprite", that means a combination of several sprites into a single one.
- [Text](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=text): Bring a textbox graphic item.
- [Threads](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=threads): Multithreading functions.
- Tilemap: A tilemap  graphic element compatible with Tiled Level Editor configuration format.
- [Unix](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=unix): Some specific to unix funtions (a better popen)
- [Window](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=window): Bring the Window object and screen specific functions.

### Contexts

Here is the list of existing contexts:

- [Splash](http://hangedbunnystudio.com/sub/liblapin/index.php?pag=4&doc=manual&mod=splash): The Hanged Bunny Studio splash screen. It can be used to learn how to create contexts.
- Loading: A loading screen that can be customized.

Here is the list of currently being programmed contexts:
- Dressing: A dressing game like context. (Contains actually several contexts: Clothe closet screen, Dressing screen)
- Depth: A tilemap based context that mix raytraced shadows, normal map and parralax to create an impressive 3D feeling.

The wishlist:
- GUI: A gui context that bring several GUI objects (that can be customized)
- FileFinder: Based on GUI, a context that present to the user his file system to let him choose a file.
