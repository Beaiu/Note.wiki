### 显示菜单
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Cinemachine;

public class Button_Build : MonoBehaviour
{
    public GameObject PanelBuild;
    public GameObject ButtonBuild;

    public void OpenBuildMenu()
    {

        Vector3 pos = ButtonBuild.transform.position;
       
        if (PanelBuild != null)
        {
            if (PanelBuild.activeSelf is true)
            {
                PanelBuild.SetActive(false);
                pos.y -= 115;
                ButtonBuild.transform.position = pos;
            }
            else
            {
                PanelBuild.SetActive(true);
                pos.y += 115;
                ButtonBuild.transform.position = pos;
            }
        } 
    }
}

```