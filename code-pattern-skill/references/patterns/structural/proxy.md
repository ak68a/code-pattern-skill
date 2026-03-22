# Proxy

**Category:** Structural
**Reference:** [refactoring.guru](https://refactoring.guru/design-patterns/proxy)

## Intent

Proxy is a structural design pattern that lets you provide a substitute or placeholder for another object. A proxy controls access to the original object, allowing you to perform something either before or after the request gets through to the original object.

## Problem

A massive object consuming lots of system resources is needed only occasionally. You could implement lazy initialization, but this would mean duplicating deferred initialization code in every client that uses the object. Ideally, you want this code in the object's class itself, but that isn't always possible (e.g., the class is part of a third-party library).

## Solution

Create a proxy class with the same interface as the original service object. Update the app so it passes the proxy to all original object's clients. Upon receiving a request, the proxy creates a real service object and delegates all work to it. The proxy can perform lazy initialization, caching, access control, or logging before/after passing the request through.

## Real-World Analogy

A credit card is a proxy for a bank account, which is a proxy for cash. Both implement the same interface: they can make a payment. The consumer doesn't need to carry loads of cash. The shop owner doesn't risk losing the deposit on the way to the bank.

## Structure

1. **Service Interface** -- declares the interface of the Service. The proxy must follow this interface to disguise itself as a service object.
2. **Service** -- a class providing useful business logic.
3. **Proxy** -- has a reference field pointing to a service object. After processing its task (lazy init, logging, access control, caching), it passes the request to the service object.
4. **Client** -- works with both services and proxies via the same interface. You can pass a proxy into any code expecting a service object.

### Common Proxy Types

- **Virtual Proxy (Lazy Initialization)** -- defer creation of a heavyweight service object until actually needed. For database connections, file handles, etc.
- **Protection Proxy (Access Control)** -- only allow specific clients to use the service object. For systems where objects have different access rights.
- **Remote Proxy** -- provide a local representative for a service object located on a remote server. Handle network communication details.
- **Logging Proxy** -- keep a history of requests to the service object. Log each request before passing it to the service.
- **Caching Proxy** -- cache results of client requests and manage the cache lifecycle. Particularly useful for recurring requests returning the same results.
- **Smart Reference** -- dismiss a heavyweight service object when no clients use it. Track all clients that obtained a reference; periodically check if they're still active.

## Pseudocode

```
// The interface that both the real service and proxy share
interface ThirdPartyYouTubeLib is
    method listVideos()
    method getVideoInfo(id)
    method downloadVideo(id)

// The concrete implementation of a service connector
class ThirdPartyYouTubeClass implements ThirdPartyYouTubeLib is
    method listVideos() is
        // Send an API request to YouTube.
    method getVideoInfo(id) is
        // Get metadata about some video.
    method downloadVideo(id) is
        // Download a video file from YouTube.

// Caching proxy -- same interface, adds caching
class CachedYouTubeClass implements ThirdPartyYouTubeLib is
    private field service: ThirdPartyYouTubeLib
    private field listCache, videoCache
    field needReset

    constructor CachedYouTubeClass(service: ThirdPartyYouTubeLib) is
        this.service = service

    method listVideos() is
        if (listCache == null || needReset)
            listCache = service.listVideos()
        return listCache

    method getVideoInfo(id) is
        if (videoCache == null || needReset)
            videoCache = service.getVideoInfo(id)
        return videoCache

    method downloadVideo(id) is
        if (!downloadExists(id) || needReset)
            service.downloadVideo(id)

// Client code -- works with proxy through the interface
class YouTubeManager is
    protected field service: ThirdPartyYouTubeLib

    constructor YouTubeManager(service: ThirdPartyYouTubeLib) is
        this.service = service

    method renderVideoPage(id) is
        info = service.getVideoInfo(id)
        // Render the video page.

    method renderListPanel() is
        list = service.listVideos()
        // Render the list of video thumbnails.

    method reactOnUserInput() is
        renderListPanel()
        renderVideoPage(selectedId)

// Application configures proxy and real service
class Application is
    method init() is
        youTubeService = new ThirdPartyYouTubeClass()
        youTubeProxy = new CachedYouTubeClass(youTubeService)
        manager = new YouTubeManager(youTubeProxy)
        manager.reactOnUserInput()
```

## Applicability

**Lazy initialization (virtual proxy)** -- when you have a heavyweight service object wasting system resources by being always up, even though it's only needed occasionally.

**Access control (protection proxy)** -- when you want only specific clients to use the service object, for instance when objects are crucial parts of an operating system and clients are various launched applications.

**Local execution of a remote service (remote proxy)** -- when the service object is located on a remote server.

**Logging requests (logging proxy)** -- when you want to keep a history of requests to the service object.

**Caching request results (caching proxy)** -- when you need to cache results of client requests and manage the cache lifecycle, especially when results are quite large.

**Smart reference** -- when you need to dismiss a heavyweight object once no clients use it.

## How to Implement

1. If there's no pre-existing service interface, create one to make proxy and service objects interchangeable. Extracting the interface from the service class isn't always possible (requires changing all service clients to use that interface). Plan B: make the proxy a subclass of the service class.
2. Create the proxy class with a field for storing a reference to the service. Usually proxies create and manage the whole lifecycle of their services. On rare occasions, a service is passed to the proxy via a constructor by the client.
3. Implement the proxy methods according to their purposes. In most cases, after doing some work, the proxy should delegate to the service object.
4. Consider introducing a creation method that decides whether the client gets a proxy or a real service. This can be a simple static method in the proxy class or a full-blown factory method.
5. Consider implementing lazy initialization for the service object.

## Pros and Cons

### Pros
- Control the service object without clients knowing.
- Manage the lifecycle of the service object even when clients don't care about it.
- Works even if the service object isn't ready or available.
- Open/Closed Principle -- introduce new proxies without changing the service or clients.

### Cons
- Code becomes more complicated with the additional class.
- Response from the service might get delayed.

## Relations with Other Patterns

- Adapter provides a different interface to the wrapped object. Proxy provides the same interface. Decorator provides an enhanced interface.
- Facade is similar to Proxy in that both buffer a complex entity and initialize it on their own. Unlike Facade, Proxy has the same interface as its service object, making them interchangeable.
- Decorator and Proxy have similar structures but very different intents. Both are built on composition. Proxy usually manages the lifecycle of its service object on its own; composition of Decorators is always controlled by the client.
