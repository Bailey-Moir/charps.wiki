# Putting it all together
The below is everything put together to make a VERY basic example game.

**main.cpp**
```c++
#include <iostream>
#include "window.h"
#include "gameobject.h"
#include "spriterenderer.h"
#include "rigidbody.h"

using namespace Charps;

int main() {
	Window window(1000, 750, "");
	
	Shader shader = Shader("mainVertex.glsl", "mainFragment.glsl");
	shader.start();

	GameObject player;
	SpriteRenderer sr(player, &shader);
	RigidBody rb(player, 1);

	GameObject obj;
	SpriteRenderer obj_sr(obj, &shader);
	RigidBody obj_rb(obj, 1);

	obj.transform.position = Vector2<double>(0, -2);
	obj_rb.gravity = 0;
	obj_sr.setColor(0.5, 0.5, 0.5);

	while (!glfwWindowShouldClose(window.windowGLFW)) {
		window.update();

		char title[50];
		sprintf_s(title, "Game: %.2f FPS", 1/window.time.deltaTime);
		window.setTitle(title);

		rb.editingForce = Vector2<double>(window.input.getAxisValue("horizontal"), window.input.getAxisValue("vertical"));
		if (window.input.keyDown(GLFW_KEY_ESCAPE)) {
			rb.editingForce = Vector2<double>(0);
			rb.velocity = Vector2<double>(0);
			player.transform.position = Vector2<double>(0);
		}

		if (window.input.keyDown(GLFW_KEY_F)) rb.gravity = -9.81;
		else rb.gravity = 0;

		// RENDERING
		window.render();
	}

	glfwTerminate();
	return 0;
}
```


**mainVertex.glsl**
```c++
#version 330

layout (location = 0) in vec2 position;
layout (location = 1) in vec4 color;

out vec4 passColor;

void main()
{
    passColor = color;
	gl_Position = vec4(position, 0.0, 1.0);
	//colors are only applied to top left vertex;
}
```


**mainFragment.glsl**
```c++
#version 330
out vec4 outColor;
in vec4 passColor; // the input variable from the vertex shader (same name and same type)  

void main()
{
	outColor = passColor;
}
```