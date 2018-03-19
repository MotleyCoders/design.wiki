# Ahh, get it out!  Get it out of my head!

## Clint
  * Keep API Simple - One of the appeals of hain was the simplicity of its API, I think we should aim for that as well.  
    * If we can keep the *required* API simple, yet allow for expanded *optional* functionality I think that would be even better.
  * Keep the Core Tight - Like Heejin did with hain, much of the user-functionality was written as plugins (he ate his own API).  
  * Threading / Concurrency - I think the original design could be improved by threading and concurrency
  * Sandboxing - We *can* sandbox tightly what plugins can do, but should we?  
    * We could also offer a few 'permissions' that the user could grant that would allow plugins to do specific security related things (such as local file access, global hotkeys or some other such thing) - This just goes hand in hand with protecting users from aberrant plugins with too much power.  (Maybe we shouldn't try to be the police, dunno)
  * Cross Plugin Communication / API - I think there are some great possibilities for plugin authors to expand on 'services' for plugins.  Think of it as an npm module for hain plugins.  An example might be a plugin that just provides website favicon services to other plugins.
