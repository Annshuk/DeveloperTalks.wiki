Useful tips:

When a hyperlink opens a new browser window or tab you should add the **rel="noopener"** attribute to the link. This prevents the new page from reaching back to control the initial page.

source: [rel='noopener'](https://love2dev.com/blog/rel-noopener/)

### Replace useRef with useState + createRef

useRef() is basically useState({current: initialValue })[0].

With insights from the tldr section, we now can further conclude:

`useRef(null) is basically useState(React.createRef())[0].`
