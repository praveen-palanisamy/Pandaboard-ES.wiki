Assuming you are running linux on the target board, pandaboard ES in this case,   
Open a terminal and install opengl benchmarking utility by entering `sudo apt-get install glmark2 glmark2-es2`         
* Running a hardware accelerated opengl benchmark:   
Run by entering `glmark2-es2` in the terminal   
Running this on the Pandaboard ES, generates a benchmark utilizing the Powervr SGX 540. This is what i got on my board:   
       praveen@Pandaboard-ES:~$ glmark2-es2       
    PVR:(Warning): LoadWSModule: Window system module libpvrws_KMS.so did not validate native display [98, /generic_ws.c]       
    PVR:(Warning): LoadWSModule: Window system module libpvrws_WAYLAND.so did not validate native display [98, /generic_ws.c]       
    PVR:(Warning): PVRSRVOpenDCDevice: Warning - 138 returned [80, /bridged_pvr_dc_glue.c]       
    =======================================================   
        glmark2 2011.09   
    =======================================================   
        OpenGL Information   
        GL_VENDOR:     Imagination Technologies   
        GL_RENDERER:   PowerVR SGX 540   
        GL_VERSION:    OpenGL ES 2.0 build 1.9@2166536   
    =======================================================   
    [build] use-vbo=false:  FPS: 71   
    [build] use-vbo=true:  FPS: 91   
    [texture] texture-filter=nearest:  FPS: 100   
    [texture] texture-filter=linear:  FPS: 98   
    [texture] texture-filter=mipmap:  FPS: 104   
    [shading] shading=gouraud:  FPS: 79   
    [shading] shading=blinn-phong-inf:  FPS: 81   
    [shading] shading=phong:  FPS: 73   
    [bump] bump-render=high-poly:  FPS: 54  
    [bump] bump-render=normals:  FPS: 88   
    [effect2d] kernel=0,1,0;1,-4,1;0,1,0;:  FPS: 44   
    [effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;:  FPS: 17   
    [pulsar] light=false:quads=5:texture=false:  FPS: 94   
    [desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4:  FPS: 20   
    [conditionals] fragment-steps=0:vertex-steps=0:  FPS: 97   
    [conditionals] fragment-steps=5:vertex-steps=0:  FPS: 67   
    [conditionals] fragment-steps=0:vertex-steps=5:  FPS: 97   
    [function] fragment-complexity=low:fragment-steps=5:  FPS: 83   
    [function] fragment-complexity=medium:fragment-steps=5:  FPS: 58   
    [loop] fragment-loop=false:fragment-steps=5:vertex-steps=5:  FPS: 83   
    [loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5:  FPS: 71   
    [loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5:  FPS: 54   
    =======================================================    
                                  glmark2 Score: 73    
    =======================================================     
* You can run the benchmark with Mesa software rendering, by entering `glmark2`   
On my pandaboard ES I got the following result:   
    
    =======================================================    
        glmark2 2011.09    
    =======================================================    
        OpenGL Information    
        GL_VENDOR:     Mesa Project    
         GL_RENDERER:   Software Rasterizer    
        GL_VERSION:    2.1 Mesa 8.0.4    
    =======================================================    
    [build] use-vbo=false:  FPS: 5    
    [build] use-vbo=true:  FPS: 5    
    [texture] texture-filter=nearest:  FPS: 9   
    [texture] texture-filter=linear:  FPS: 8    
    [texture] texture-filter=mipmap:  FPS: 8    
    [shading] shading=gouraud:  FPS: 3    
    [shading] shading=blinn-phong-inf:  FPS: 1   
    [shading] shading=phong:  FPS: 1    
    [bump] bump-render=high-poly:  FPS: 1   
    [bump] bump-render=normals:  FPS: 2    
    [effect2d] kernel=0,1,0;1,-4,1;0,1,0;:  FPS: 0    
    [effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;:  FPS: 0   
    [pulsar] light=false:quads=5:texture=false:  FPS: 5   
    [desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4:  FPS: 0    
    [conditionals] fragment-steps=0:vertex-steps=0:  FPS: 2    
    [conditionals] fragment-steps=5:vertex-steps=0:  FPS: 0   
    [conditionals] fragment-steps=0:vertex-steps=5:  FPS: 2   
    [function] fragment-complexity=low:fragment-steps=5:  FPS: 1   
    [function] fragment-complexity=medium:fragment-steps=5:  FPS: 0    
    [loop] fragment-loop=false:fragment-steps=5:vertex-steps=5:  FPS: 1   
    [loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5:  FPS: 1    
    [loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5:  FPS: 0   
    =======================================================   
                                  glmark2 Score: 2    
    =======================================================   