# Facade

**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/facade)

## Intent

Facade is a structural design pattern that provides a simplified interface to a library, a framework, or any other complex set of classes.

## Problem

Your code must work with a broad set of objects from a sophisticated library or framework. You need to initialize all objects, track dependencies, execute methods in the correct order. Business logic becomes tightly coupled to implementation details of third-party classes, making it hard to comprehend and maintain.

## Solution

A facade class provides a simple interface to a complex subsystem. It might provide limited functionality compared to working with the subsystem directly, but includes only the features clients actually care about. Handy when you need to integrate with a sophisticated library but only need a tiny bit of its functionality.

For example, an app that uploads cat videos to social media could potentially use a professional video conversion library, but only needs a class with a single `encode(filename, format)` method. That class is the facade.

## Real-World Analogy

When you call a shop to place a phone order, the operator is your facade to all services and departments. They provide a simple voice interface to the ordering system, payment gateways, and delivery services.

## Structure

1. **Facade** -- provides convenient access to a particular part of the subsystem's functionality. Knows where to direct client requests and how to operate all moving parts.
2. **Additional Facade** -- can be created to prevent polluting a single facade with unrelated features. Usable by both clients and other facades.
3. **Complex Subsystem** -- dozens of various objects. Subsystem classes aren't aware of the facade's existence. They operate within the system and work with each other directly.
4. **Client** -- uses the facade instead of calling subsystem objects directly.

## Pseudocode

```
class VideoFile
class OggCompressionCodec
class MPEG4CompressionCodec
class CodecFactory
class BitrateReader
class AudioMixer

// Facade hides framework complexity behind simple interface
class VideoConverter is
    method convert(filename, format):File is
        file = new VideoFile(filename)
        sourceCodec = (new CodecFactory).extract(file)
        if (format == "mp4")
            destinationCodec = new MPEG4CompressionCodec()
        else
            destinationCodec = new OggCompressionCodec()
        buffer = BitrateReader.read(filename, sourceCodec)
        result = BitrateReader.convert(buffer, destinationCodec)
        result = (new AudioMixer()).fix(result)
        return new File(result)

class Application is
    method main() is
        convertor = new VideoConverter()
        mp4 = convertor.convert("funny-cats-video.ogg", "mp4")
        mp4.save()
```

## Applicability

**Use when you need a limited but straightforward interface to a complex subsystem.** Subsystems grow complex over time. Even applying design patterns creates more classes. The Facade provides a shortcut to the most-used features fitting most client requirements.

**Use when you want to structure a subsystem into layers.** Create facades to define entry points to each level. Reduce coupling between subsystems by requiring them to communicate only through facades. For example, a video conversion framework broken into video and audio layers, each with its own facade.

## How to Implement

1. Check whether it's possible to provide a simpler interface than the existing subsystem. You're on track if this interface makes client code independent from many subsystem classes.
2. Declare and implement this interface in a new facade class. Redirect calls to appropriate subsystem objects. The facade should handle initialization and lifecycle management unless the client already does this.
3. Make all client code communicate with the subsystem only via the facade. This protects client code from subsystem changes.
4. If the facade becomes too big, consider extracting part of its behavior into a new, refined facade class.

## Pros and Cons

### Pros
- Isolate code from the complexity of a subsystem.

### Cons
- A facade can become a god object coupled to all classes of an app.

## Relations with Other Patterns

- Facade defines a new interface for existing objects; Adapter makes the existing interface usable. Adapter usually wraps one object; Facade works with an entire subsystem.
- Abstract Factory can serve as an alternative to Facade for hiding how subsystem objects are created.
- Flyweight shows how to make many little objects; Facade shows how to make a single object representing an entire subsystem.
- Facade and Mediator have similar jobs (organizing collaboration between tightly coupled classes). Facade defines a simplified interface without new functionality; the subsystem is unaware of the facade. Mediator centralizes communication; components only know the mediator.
- Facade can often be a Singleton since a single facade object is sufficient in most cases.
- Facade is similar to Proxy in that both buffer a complex entity. Unlike Facade, Proxy has the same interface as its service object, making them interchangeable.
