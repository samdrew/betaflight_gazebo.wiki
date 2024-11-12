The final stage is integrating the code in this repository with the remainder of the infrastructure.

This is effectively a matter of starting the components one-by-one and ensuring they all connect correctly. When this occurs 

# Addendum: Splitting up the Deployment

Different deployment options are possible, but some are difficult, or simply do not work.

## Gazebo over X-forwarding (fails)

Using xQuartz on MacOS to create a X-Forwarding SSH session (`ssh -X`) does not work. xQuartz is limited to OpenGL 2.1, so Ogre2 will not run (requiring OpenGL 3.3), and to the best of my knowledge there isn't another client-side X rendering option for MacOS. When trying to run with the older Ogre as the rendering engine (`gz sim shapes.sdf --render-engine ogre`), a segfault occurs

```
(2024-11-12 10:43:06.163) [info] [RenderEngineManager.cc:455] [GUI] Loading plugin [gz-rendering-ogre]
Stack trace (most recent call last):
#3    Object "[", at 0, in nil
#2    Object "/lib/x86_64-linux-gnu/libc.so.6", at 0x7a7324c4531f, in 
#1    Object "/lib/x86_64-linux-gnu/libgz-tools2-backward.so.2.0.1", at 0x7a7323441c2a, in backward::SignalHandling::sig_handler(int, siginfo_t*, void*)
#0    Object "/lib/x86_64-linux-gnu/libgz-tools2-backward.so.2.0.1", at 0x7a7323441ad9
```

This does not seem to be a workable solution for MacOS (although works fine Linux to Linux).