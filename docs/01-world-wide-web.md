# World Wide Web (WWW)

The World Wide Web (WWW), commonly known as the Web, is a system of interlinked documents and resources that people access over the Internet. When you open a website in a browser, you are using the Web.

<img src="../pics/hypertext.png" alt="Simplified view of hypertext: documents linked together through hyperlinks" width="700">

The diagram above illustrates two key concepts that make the Web work:

- **Hyperlink** — a clickable reference that connects to another document or resource. In the diagram, the blue underlined labels (B, D, E, etc.) are hyperlinks. For example, clicking hyperlink "B" in document A takes you to document B.

- **Hypertext** — the portion of text within a document that contains hyperlinks (shown as the green highlighted area in document A). Unlike a novel that you read from start to finish, hypertext is *non-linear* — you choose where to go next by following links.

> **Web vs. Internet:** The Web and the Internet are not the same thing. The **Internet** is the global networking infrastructure that connects computers and networks. The **Web** is an information system that runs *on top of* the Internet, primarily using HTTP and HTTPS. Other Internet services — such as e-mail, DNS, and SSH — operate independently of the Web.

The Web is one of the most widely used services on the Internet. It helped transform the Internet from the realm of technicians and academics into an everyday resource, reshaping how people communicate, work, and access information.

## History of Hypertext

Before the Web, applications such as e-mail allowed users to send and receive messages, and FTP allowed users to access files on a server. However, neither was designed to provide an integrated system for linking and navigating between documents.

Hypertext addressed this gap. By embedding links directly within documents, it enabled users to navigate between related resources with a single click. Without such a mechanism, documents remained isolated and unconnected.

The ideas behind hypertext go back far beyond the Web and even electronic computers. Vannevar Bush (1890–1974) is widely regarded as an early pioneer of the concept. In his 1945 essay *As We May Think*, he described a theoretical device called the **Memex**, which was intended to store and retrieve documents. He introduced the concept of a *trail* that would link together related information to make it easier to organize and access.

Bush's ideas inspired several researchers. Among them was Ted Nelson, who began work on a system called **Xanadu** in 1960 — one of the earliest hypertext software projects — and later coined the term *hypertext* in 1965.

## Development and Growth of the World Wide Web

In 1989, Tim Berners-Lee, a researcher at CERN[^1], proposed the idea of creating a web of electronically-linked documents. The rapidly growing Internet was the obvious medium for this project. In 1990, he designed the first version of the Hypertext Transfer Protocol (HTTP), along with several other key components of the Web, including Uniform Resource Identifiers (URIs) and the Hypertext Markup Language (HTML). That same year, the first Web browser and server became operational at CERN. In 1993, CERN made the Web software freely available, facilitating its widespread adoption.

<p align="left">
  <img src="../pics/tim-berners-lee.jpg" alt="Tim Berners-Lee" width="180"><br>
  <strong>Tim Berners-Lee</strong> — Inventor of the World Wide Web
</p>

The ability to link documents and files together had tremendous appeal, and creative individuals quickly found many uses for the new technology. The early 1990s saw a flurry of development activity. Web server and client software was developed and refined. Several early graphical browsers appeared — including Erwise (1992) and ViolaWWW (1992) — but it was **Mosaic** in 1993 that brought the Web to mainstream audiences. Developed at the National Center for Supercomputer Applications (NCSA) by Marc Andreessen, Eric Bina, and their colleagues, Mosaic was the first widely popular graphical Web browser.

<p align="left">
  <img src="../pics/mosaic.png" alt="Marc Andreessen and Eric Bina" width="450"><br>
  <strong>Marc Andreessen</strong> (left) and <strong>Eric Bina</strong> (right) — Co-creators of Mosaic
</p>

Mosaic supported multiple Internet protocols, including FTP, Telnet, NNTP, and Gopher. Its intuitive interface, reliability, and simple installation contributed to its popularity. Mosaic popularized the display of images inline with text, rather than in separate windows, making Web pages more visually appealing and accessible. Andreessen eventually went on to co-found Netscape Communications. NCSA officially discontinued Mosaic in January 1997.

> **Note:** For more on the story of Mosaic and its impact, see this video:
> [The Story of Mosaic - The Browser That Changed the Internet](https://youtu.be/tLOSPkVdrto)

Once the Web started to take shape, it grew rapidly. In early 1993, there were approximately 50 known Web servers. By December 1993, surveys had identified more than 600 websites. By the mid-1990s, the Web had become a major source of Internet traffic, and by the end of the decade, millions of websites were accessible worldwide.

## The World Wide Web Today

The growth in the size of the Web has been remarkable, but its growth in scope is even more significant. Early hypertext systems were limited to text documents. Today, the concept of hypertext extends to **hypermedia**, in which interconnected resources may include not only text but also images, audio, video, and other multimedia content.

The Web has also evolved beyond simple document retrieval. Modern websites offer a wide range of services — from online shopping and entertainment to Web-based e-mail, discussion forums, and interactive applications. This evolution has blurred the lines between traditional software and Web-based services.

The Web's impact on business and society was profound. In the early 1990s, large corporations viewed it as a curiosity; by the end of the decade, it was a business necessity. For millions of individuals and families, Internet access became a utility as essential as telephone service. The resulting surge in Web traffic drove billions of dollars in investment in Internet infrastructure. While the rapid growth of the early years has moderated, the Web continues to expand and mature as a central information and service resource on the Internet.

## World Wide Web Components

The Web became successful because it combined the concept of hypertext with several other technologies to create a comprehensive system for interactive communication. The functional components of the World Wide Web are shown below.

<img src="../pics/major-functional-components-of-the-world-wide-web.png" alt="Figure 413: Major Functional Components of the World Wide Web" width="650">

### Hypertext Markup Language (HTML)

Web documents look similar to regular text files but include special instructions that tell a program how to structure and display the content. These instructions are interspersed with the actual text and are written according to the syntax of a markup language. Adding these extra elements to a document's content is commonly called **marking up** the document.

The term *markup language* comes from the book publishing industry. Before a book is typeset and printed, a copy editor reads the manuscript and places marks on it to tell the compositor how to format the text — for example, drawing a wavy line under text to indicate boldface. In a similar way, Web page content is marked up with instructions for a browser to interpret.

<img src="../pics/effect-of-html-boldface-tags.png" alt="Figure 414: Effect of HTML boldface tags" width="600">

The standard markup language used by the Web is the **Hypertext Markup Language (HTML)**. HTML was originally influenced by Standard Generalized Markup Language (SGML), defined in ISO 8879:1986. Early standardized versions of HTML were defined as applications of SGML, while modern HTML defines its own syntax and parsing rules through the WHATWG HTML Living Standard.

HTML defines a set of elements, represented using *tags*, for describing the structure and semantics of a Web document. These elements represent headings, paragraphs, hyperlinks, lists, tables, images, multimedia content, interactive forms, and more. In modern Web development, three technologies work together:

| **Technology**               | **Role** |
| ---------------------------- | --- |
| HTML                         | Structure and semantics |
| CSS (Cascading Style Sheets) | Style and layout |
| JavaScript                   | Behavior and interactivity |

> **Note:** HTML, CSS, and JavaScript are outside the scope of this series. This series focuses on HTTP — the protocol that transfers Web resources between clients and servers, regardless of their format.

### Hypertext Transfer Protocol (HTTP)

HTTP is an application-layer protocol that powers the Web by enabling communication between clients and servers. It began as a simple protocol for transferring HTML documents and has evolved into a general-purpose request-response messaging protocol.

Modern HTTP supports a wide range of media types, persistent connections (reusing a single connection for multiple requests), caching (storing responses locally to avoid repeated transfers), proxying (relaying requests through intermediary servers), and authentication. HTTP/2 and HTTP/3 also support **multiplexing**, which allows multiple requests and responses to be in progress at the same time over a single connection.

> **Note:** These topics are covered in detail later in this series: [HTTP Connections](03-http-connections.md) for persistent connections, [HTTP Caching](10-http-caching.md) for caching, [HTTP Intermediaries](09-http-intermediaries.md) for proxying, and [HTTP Authentication](14-http-authentication.md) for authentication.

### Uniform Resource Identifiers (URIs)

Every resource on the Web — a page, an image, a video — needs an address so that browsers can find it. That address is called a **Uniform Resource Identifier (URI)**: a compact string of characters that identifies a resource. Two related terms come up frequently:

- **Uniform Resource Locator (URL)** — a URI that also tells you *how* and *where* to reach the resource. When you type an address into your browser's address bar, you are using a URL.

- **Uniform Resource Name (URN)** — a URI that gives a resource a persistent name (using the `urn` scheme) without specifying its location. URNs are rarely encountered in everyday browsing.

In practice, the Web uses URLs almost exclusively. A Web URL typically starts with `http` or `https` and combines several pieces of information into a single string. Here is an example broken down into its parts:

**Full example:** `https://example.com:443/users/42?view=full#profile`

| **Component** | **Description** | **Example** |
| ------------- | --------------- | ----------- |
| Scheme        | The protocol the browser should use | `https` |
| Authority     | The server to contact (host and optional port) | `example.com:443` |
| Path          | Which resource to request on that server | `/users/42` |
| Query         | Extra parameters passed to the server | `?view=full` |
| Fragment      | A specific section within the page (used by the browser only, not sent to the server) | `#profile` |

The path may point to a static file (such as an HTML page or image), a dynamically generated page (such as search results), or another type of resource.

URLs are essential to the Web because they pack everything a browser needs to locate a resource into one compact string — exactly what hypertext linking requires. While URLs are closely associated with the Web, other Internet protocols use them as well.

### Hyperlinks

As described [earlier](#world-wide-web-www), hyperlinks are clickable references that connect documents and resources on the Web. In HTML, they are created using the `<a>` element with an `href` attribute (Hypertext REFerence), which specifies the destination URL:

```html
<a href="https://www.example.com">Visit Example.com</a>
```

A hyperlink can point to another section of the same page, a different page on the same site, or an entirely different website. Taken together, all the hyperlinks on the Web form a structure called the **webgraph** — a directed graph where nodes are pages (URLs) and edges are the links between them.

Over time, many linked resources disappear, move, or change. This phenomenon is called **link rot**, and the affected hyperlinks are often called **dead links**. The ephemeral nature of Web content has prompted efforts to archive websites. The **Internet Archive**, active since 1996, is the best known of these efforts.

### Web Hardware and Software

The components described above (HTML, HTTP, and URIs) are supplemented by the hardware and software that implement client/server communication on the Web: **Web servers** and **Web browsers**.

- **Web servers** are software programs that accept HTTP requests from clients and return HTTP responses. A Web server may serve static resources (such as HTML files and images) directly, generate dynamic content (such as search results), or forward requests to backend application servers. Web server software can run on physical machines, virtual machines, or cloud infrastructure.

    > For more on web servers and the types of content they serve, see [Web Servers](https://github.com/ManiAm/web-infrastructure/blob/master/docs/01_web_servers.md) and [Web Content](https://github.com/ManiAm/web-infrastructure/blob/master/docs/04_web_content.md).

- **Web browsers** are client applications that retrieve, interpret, and render Web resources. They implement HTTP communication, HTML parsing, CSS rendering, JavaScript execution, caching, security mechanisms, and multimedia playback. Modern browsers provide a full runtime environment for interactive Web applications.

*Selected Web browsers and their initial public release years:*

| **Year** | **Web Browser** |
| --- | --- |
| 1993 | Mosaic |
| 1994 | Netscape Navigator |
| 1995 | Internet Explorer |
| 1996 | Opera |
| 2003 | Apple Safari |
| 2004 | Mozilla Firefox |
| 2008 | Google Chrome |
| 2015 | Microsoft Edge |

Viewing a Web page typically begins by either typing a URL into a browser's address bar or clicking a hyperlink. The browser then initiates a series of background communication messages to fetch and display the requested page. This process of viewing pages and following links from one to another is known as **browsing**, **Web surfing**, or **navigating the Web**.

[^1]: CERN is the European Organization for Nuclear Research, located near Geneva on the French–Swiss border. The acronym originates from *Conseil Européen pour la Recherche Nucléaire*, the provisional European council established in 1952.

---

[Next: HTTP Versions →](02-http-versions.md)
