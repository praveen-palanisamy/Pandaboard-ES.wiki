Qt 4.x used a platform plugin for the OpenGL ES 2
```The platform plugin approach: the HW platform is expected to provide OpenGL ES2 and any other additional HW acceleration on top of that as part of the platform. With GLES2 every screen update in Qt5 happens via an OpenGL ES texturing operation, rather than any other means. In addition to this fundamental change, Qt brings in another major programming model update- that of QML, Qt3D.

(SGX based) platforms: with the elimination of the display plugin, Qt5 no longer uses or supports blits via pvr2d or wsegl and instead directly uses the egl (window) capabilities exposed by the GL driver. This eliminates immediately a large portion of pvr2d/wsegl version related issures that cropped up in earlier Qt versions.```   
   
   
Qt 5 configuration options n flags : http://qt.developpez.com/doc/5.0-snapshot/configure-options/   
   
   
**Dont forget to shadow build. make confclean isnt supported in Qt5. re-configuration will be a problem**   