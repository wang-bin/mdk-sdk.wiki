If your program provides it's own OpenGL context
- setVideoSurfaceSize(): frame buffer size. usually the window size. call it when window is resized
- setRenderCallback(): the callback is called when a new frame can be rendered. you can notify your rendering thread to render a video
- renderVideo(): rendering thread is notified and draw the frame. A valid context is requred.