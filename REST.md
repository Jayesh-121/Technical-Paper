# Representational State Transfer (REST)

## Introduction

Representational State Transfer (REST) is an architectural style for
designing distributed systems, particularly web services and APIs. REST
was introduced and formally defined by Roy Fielding in his 2000 doctoral
dissertation. It is not a protocol or standard but a set of
architectural constraints that promote scalability, simplicity, and
maintainability.

REST is most commonly implemented over HTTP, leveraging its methods,
status codes, headers, and resource-based structure.

------------------------------------------------------------------------

## Core Concepts of REST

### Resources

A resource is any identifiable entity exposed by an API. Resources
represent nouns, not actions.

Examples:

    /users
    /users/123
    /orders/456

Each resource is identified by a unique URI.

------------------------------------------------------------------------

### Representations

Clients interact with resources through representations. A
representation describes the current state of a resource.

Common formats: - JSON - XML - HTML - Plain text

The format is negotiated using HTTP headers such as `Accept` and
`Content-Type`.

------------------------------------------------------------------------

## REST Architectural Constraints

A system must follow these constraints to be considered RESTful.

------------------------------------------------------------------------

### Client--Server Architecture

The client and server are separated:

-   Client handles user interface and user experience
-   Server handles data storage and business logic

This separation improves scalability and independent evolution of
components.

------------------------------------------------------------------------

### Statelessness

Each request must contain all information needed to process it.

-   The server does not store session state
-   Authentication data is sent with every request

Benefits include scalability, reliability, and easier horizontal
scaling.

------------------------------------------------------------------------

### Cacheability

Responses must define whether they can be cached.

Common headers: - Cache-Control - ETag - Last-Modified - Expires

Caching improves performance and reduces server load.

------------------------------------------------------------------------

### Uniform Interface

This is the most important REST constraint and consists of four
sub-parts.

#### Resource Identification

Resources are uniquely identified using URIs.

#### Manipulation Through Representations

Clients modify resources by sending representations.

Example:

    PUT /users/42

#### Self-Descriptive Messages

Each message contains enough information to be understood without
external context.

#### HATEOAS

Responses may include links to related resources, enabling dynamic
navigation.

Example:

``` json
{
  "id": 42,
  "links": {
    "self": "/users/42",
    "orders": "/users/42/orders"
  }
}
```

------------------------------------------------------------------------

### Layered System

The architecture may contain multiple layers such as proxies, gateways,
or load balancers. The client does not need to know whether it is
communicating directly with the server.

------------------------------------------------------------------------


## HTTP Methods in REST

- GET  -    Retrieve a resource
- POST  -   Create a new resource
- PUT   -   Replace a resource
- PATCH  -  Partially update a resource
- DELETE  - Remove a resource

### Idempotency

GET, PUT, and DELETE are idempotent. POST is not.

------------------------------------------------------------------------

## HTTP Status Codes

Status codes indicate the result of a request.

### Categories

-   1xx: Informational
-   2xx: Success
-   3xx: Redirection
-   4xx: Client Error
-   5xx: Server Error

### Common Codes

  Code   Meaning
  ------ -----------------------
  200    OK
  201    Created
  204    No Content
  400    Bad Request
  401    Unauthorized
  403    Forbidden
  404    Not Found
  409    Conflict
  500    Internal Server Error

------------------------------------------------------------------------

## RESTful API Design Principles

### Resource-Oriented URLs

Use nouns instead of verbs.

Bad:

    /getUser
    /createOrder

Good:

    /users
    /orders

------------------------------------------------------------------------

### Proper Use of HTTP Methods

Actions are expressed through HTTP methods, not URL paths.

------------------------------------------------------------------------

### Versioning

APIs evolve over time.

Common strategies: - URI versioning (`/v1/users`) - Header-based
versioning - Media-type versioning

------------------------------------------------------------------------

### Error Handling

Errors should be clear, consistent, and machine-readable.

Example:

``` json
{
  "error": "Invalid input",
  "status": 400
}
```

------------------------------------------------------------------------

### Pagination, Filtering, and Sorting

APIs should support:
- Pagination (`?page=1&limit=20`) 
- Filtering(`?status=active`) 
- Sorting (`?sort=created_at`)

------------------------------------------------------------------------

## Security in REST APIs

REST relies on standard web security practices:

-   HTTPS
-   Token-based authentication (JWT, OAuth)
-   Authorization checks
-   Rate limiting
-   Input validation

------------------------------------------------------------------------

## REST vs Other API Styles

### REST vs SOAP

REST is lightweight and flexible, while SOAP is protocol-heavy and
XML-based.

### REST vs GraphQL

REST uses multiple endpoints; GraphQL uses a single endpoint with
flexible queries.

### REST vs RPC

REST is resource-oriented; RPC is action-oriented.

------------------------------------------------------------------------

## Advantages of REST

-   Simple and intuitive
-   Highly scalable
-   Platform independent
-   Widely adopted
-   Leverages HTTP standards

------------------------------------------------------------------------

## Limitations of REST

-   Over-fetching or under-fetching data
-   Multiple requests for complex relationships
-   Strict statelessness can increase payload size
-   HATEOAS is rarely fully implemented

------------------------------------------------------------------------

## Conclusion

REST is a foundational architectural style that emphasizes simplicity,
scalability, and consistency. By leveraging HTTP and focusing on
resources rather than actions, REST enables robust communication between
distributed systems. Despite newer alternatives, REST remains a core
concept in modern web development.

------------------------------------------------------------------------

## References

-   Roy Fielding -- Architectural Styles and the Design of Network-based
    Software Architectures
-   MDN Web Docs -- REST
-   RFC 7231 -- HTTP/1.1 Semantics
-   RESTful API Design Best Practices
