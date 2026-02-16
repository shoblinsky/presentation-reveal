# WebGL and Three.js Presentation

---

## SLIDE 1

Hello everyone. My name is Vsevolod Timoshenko and today I will talk about WebGL and Three.js.

These are the technologies that enable modern 3D graphics in web browsers.

---

## SECTION 2

### Slide 2.1

Let me start with the basics. WebGL is a JavaScript API that provides GPU-accelerated graphics.

Looking at this diagram, you can see the evolution: OpenGL 2.0 was adapted for mobile devices to create OpenGL ES 2.0, which then became WebGL 1.0. The same pattern happened with version 3, leading to WebGL 2.0.

All modern browsers support WebGL today, which means we can run 3D without any plugins.

### Slide 2.2

This element run on your device - example belows is real time render.

WebGL using HTML Canvas Element for entry point.

### Slide 2.3

To work with WebGL, we need to understand GLSL - the OpenGL Shading Language.

GLSL programs are called shaders, and they run directly on the GPU. This is what gives WebGL its power - the GPU can process millions of operations in parallel.

### Slide 2.4

Here is how the WebGL rendering pipeline works. Data flows from left to right: we start with mesh data, which goes through the vertex shader, then the fragment shader, and finally produces pixels on screen.

### Slide 2.5

There are two main types of shaders that work together.

The vertex shader positions each vertex in 3D space. based on camera, perspective, fov.

The fragment shader determines the color of each pixel. After vertices are positioned, the fragment shader fills in all the pixels between them.

Thery are working together create everything we see in 3D graphics.

---

## SECTION 3

### Slide 3.1

Now you might think WebGL sounds great. But there is a major problem.

Using WebGL directly is overkill. Yes, it is powerful, but is overwhelming for most tasks.

The reality is that WebGL is extremely low-level and difficult to work with.

### Slide 3.2

Next code snippets will use triangles as examples.

They are the basic building block of all 3D graphics.

Triangles have unique properties - they are always flat. GPU's optimized to render triangles very quickly.

### Slide 3.3

When you see a smooth, complex 3D model, remember this: it is actually made of thousands or millions of tiny triangles.

The triangles are so small that you cannot see the individual edges - they blend together to look smooth.

---

## SECTION 4

### Slide 4.1

Now let me show you the real problem with WebGL.

Drawing a single triangle on the screen using native WebGL requires more than 100 lines of code. Just one triangle!

### Slide 4.2

Here you can see the actual code. Look at all these steps: setting up the GPU adapter, creating shader modules, configuring the pipeline, setting up vertex buffers, mapping memory...

And this is only part of it. There are 150 more lines after this just to draw one colored triangle.

You need to manually handle shaders, buffers, and the entire graphics pipeline. It is incredibly complex.

### Slide 4.3

Now compare this to the Canvas API for 2D graphics.

The same triangle takes only 10 lines of code. We create a path, draw the lines, and stroke it. Done.

Ten lines versus one hundred.

### Slide 4.4

Now imagine you want to create a 3D prism with lighting, textures, and animation.

The complexity becomes overwhelming. You would need to understand advanced mathematics, shader programming, and low-level graphics concepts.

### Slide 4.5

This is exactly why Three.js exists - to rescue us from this complexity!

---

## SECTION 5

### Slide 5.1

Three.js is a JavaScript library that makes WebGL accessible.

It wraps all the complex WebGL code in a much simpler, higher-level interface.

Three.js is open source with an MIT license, which means it is completely free to use for any project. It has over 100,000 stars on GitHub and a very active community.

You can find it at threejs.org or on GitHub. Installing it is simple - just run "npm install three".

### Slide 5.2

The beauty of Three.js is how much it simplifies everything.

Look at this code. In just about 20 lines, we create a complete 3D scene with a rotating red cube.

We create a scene, add a cube with geometry and material, set up a camera, and render it. That is all.

Three.js handles all the complex shader code, buffer management, and pipeline setup automatically.

### Slide 5.3

Every Three.js project follows a similar structure, which makes it easy to understand.

At the core, you have the Canvas - the HTML element where everything renders.

The Scene acts as a container for all your 3D objects.

Meshes are 3D objects, made from Geometry (the shape) and Material (the surface properties).

You add Lights to illuminate your scene.

The Camera defines the viewpoint.

And the Renderer draws everything to the canvas.

Additionally, you have handlers for animation, resizing, user controls, and loading 3D models.

Once you understand this structure, you can build any Three.js application.

### Slide 5.4

---

## SECTION 6

### Slide 6.1

Now, an important question: if Three.js is so great, can we just forget about WebGL?

The answer is no.

### Slide 6.2

Three.js does not expose every capability of WebGL. Some advanced visual effects and optimizations require direct shader programming.

But here is the good news: we can mix both approaches!

We can use Three.js for the overall scene structure and built-in features, while writing custom GLSL shaders for special effects that Three.js does not provide by default.

### Slide 6.3

Here is an example of using custom shaders in Three.js.

We create a RawShaderMaterial and write our own vertex and fragment shaders. The vertex shader handles positioning, and the fragment shader sets the color.

This gives us the best of both worlds: the simplicity of Three.js combined with the full power of WebGL when we need it.

---

## SECTION 7

### Slide 7

Finally, let me mention React Three Fiber, usually called R3F.

This library brings Three.js into the React ecosystem. Instead of imperative code, we can write declarative 3D scenes using JSX syntax, just like regular React components.

This means we can use React hooks for state management, create reusable components, and benefit from React's component model.

There is also a companion library called Drei that provides pre-built components for common tasks like controls, helpers, and effects.

If you are already working with React, R3F makes 3D development feel natural and familiar.

---

## SECTION 8

### Slide 8

Let me summarize the key points.

WebGL is powerful but very complex. Working with it directly requires extensive knowledge and lots of code.

Three.js makes 3D web development accessible by providing a high-level API that handles all the complexity for us.

And when we need advanced features, we can mix Three.js with custom WebGL shaders for maximum flexibility.

### Final Slide

Thank you for your attention. I hope this presentation helped you understand how these technologies work together to enable 3D graphics on the web.

---
