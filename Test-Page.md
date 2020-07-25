## GLFW Center Window on Monitor

[https://vallentin.dev/2014/02/07/glfw-center-window](https://vallentin.dev/2014/02/07/glfw-center-window)

`void centerWindow(GLFWwindow *window, GLFWmonitor *monitor)`
`{`
    `if (!monitor)`
        `return;`

    `const GLFWvidmode *mode = glfwGetVideoMode(monitor);`
    `if (!mode)`
        `return;`

    `int monitorX, monitorY;`
    `glfwGetMonitorPos(monitor, &monitorX, &monitorY);`

    `int windowWidth, windowHeight;`
    `glfwGetWindowSize(window, &windowWidth, &windowHeight);`

    `glfwSetWindowPos(window,`
                     `monitorX + (mode->width - windowWidth) / 2,`
                     `monitorY + (mode->height - windowHeight) / 2);`
`}`