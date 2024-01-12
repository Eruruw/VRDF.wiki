![Screenshot (62)](https://github.com/Eruruw/VRDF/assets/80413912/0a7f815f-d29a-422c-b193-eb849c6c2578)

# Menu Buttons
Uses the player's raycast object to click a button, activating the event script.
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class SceneController : MonoBehaviour
{
    public void OfficeScene()
    {
        SceneManager.LoadScene("Office");
    }

    public void TrafficScene()
    {
        SceneManager.LoadScene("Traffic Collision");
    }

    public void MainMenuScene()
    {
        SceneManager.LoadScene("Main Menu");
    }
}
```

- Office \
Loads the office scene on click.
- Traffic Collision \
Loads the traffic collision scene on click.