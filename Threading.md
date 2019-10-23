In JS, we worked with asynchronous programming, as in, code did not always run from top to bottom. Threads on your computer are what accomplish this at the operating level. Depending on the resources the computer has available, some of the threads will be up and running while others won't. 

Threads are basically where code can run, in order, top to bottom. 

Sometimes we do not want code to run in order. On the android, there is one UI thread, or main thread. That is the thread that is responsible for keeping the UI running. It handles taps or scrolling, etc. from the user. If that thread is busy, the user taps and nothing happens (bad!). The UI thread is therefore precious and must be protected from long-running processes.

There are many other threads that can be used. If we want to do something that will take a long time, we ask another thread to do something instead of, say the UI-thread doing it. When the other thread is done, it sends info back to the UI thread. This way, the UI thread is kept uncluttered so the user can have his/her interaction with the app. 

- From lecture at Code Fellows, Code401-Javad6, on Oct 22 with Michelle Ferreirae