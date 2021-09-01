### Functions Naming

Functions should be named for what they do, not how they do it. In other words, don’t expose details of the implementation in the name. Why? Because how you do it may change some day, and you shouldn’t need to refactor your consuming code because of it. For example, you may load your config from a REST API today, but you may decide to bake it into the JavaScript tomorrow.

// Dirty
`const done = current >= goal;`
// Clean
`const isComplete = current >= goal;`
***

