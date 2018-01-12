* `connection`: when a client makes a connection
* `disconnect`: when a client disconnects from their server
  * must be handled

---

* A event listener `beforeunload` must be added to the window in order to not throw an exception from the server-side.