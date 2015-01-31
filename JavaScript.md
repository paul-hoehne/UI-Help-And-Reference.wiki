## JavaScript is not your enemy

For a long time JavaScript was my enemy.  It was a time sink.  I had to be good at SQL, Object Relational Mapping using Enterprise Java Beans, Java, XML, XSD, WSDL, WS-*, JSP/JSF, WebLogic server configuration, OC4J server configuration, ...  All that didn't leave much room for JavaScript, which:

1. Would fail silently in the browser.
1. Had limited debugging capabilities.
1. Would break from browser to browser.
1. Was a little challenging in 508 environments.

I had no patience for what I considered a [toy language](https://www.destroyallsoftware.com/talks/wat).  But while I wasn't looking, JavaScript grew up.  I was able to successfully avoid it even after Google Maps came on to the stage and blew everyone's mind.  Browsers vendors built in a decent level of debugging.  [Frameworks](http://jquery.com) eliminated platform specific issues.  And standards like [ARIA](http://www.w3.org/WAI/intro/aria) made it easier to develop rich applications that also could meet usability requirements.

## Developing a Positive Relationship with JavaScript

Perhaps the best way for a posterior developer to develop a positive and productive relationship with JavaScript is to use JavaScript on the server side.  [Node.js](http://www.nodejs.org) is perhaps the best known server side platform for JavaScript, although server side JavaScript is [not a new idea](https://en.wikipedia.org/wiki/Netscape_Enterprise_Server). 

### Reference Materials

The standard reference for JavaScript is [JavaScript, The Definitive Guide](http://www.amazon.com/JavaScript-Definitive-Guide-Activate-Guides-ebook/dp/B004XQX4K0/ref=sr_1_1?s=books&ie=UTF8&qid=1422718832&sr=1-1&keywords=javascript+the+definitive+guide+6th+edition).  At the time of this writing the current version is the 6th edition, so make sure your edition is greater than or equal to 6 at the time of purchase.  Reading it from cover to cover is not productive, but once and a while I'll re-read a section to reinforce some concepts that I've learned.  Basically, chapters in the book won't fully make sense until you've read other chapters further on and then go back and re-read the chapter you just read.

[JavaScript, The Good Parts](http://www.amazon.com/JavaScript-Good-Parts-Douglas-Crockford/dp/0596517742/ref=sr_1_1?s=books&ie=UTF8&qid=1422719007&sr=1-1&keywords=JavaScript+the+good+parts) is also a great resource.  The author [Douglas Crockford](http://crockford.com/) is very good at thinking deeply about good ideas in JavaScript.  Like C, JavaScript gives you plenty of rope to hang yourself and then also offers to kick the chair out from under you.  It's also worth while to search for Douglas Crockford on [YouTube](https://www.youtube.com/results?search_query=Douglas+Crockford) and watch some of his more recent talks.  

For an online reference, I tend to prefer [Mozilla's](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference).  However, Microsoft also maintains a good set of documentation.  Some browsers, like Safari, also have extensions that are Apple or platform specific.  To figure out what your browser targets can support you can look to see the notes at the bottom of the pages on Mozilla's site or you can try [Can I Use?](http://caniuse.com/#cats=JS%20API).  
