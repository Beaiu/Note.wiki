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
### Drag & Drop
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.EventSystems;

public class DragDrop : MonoBehaviour, IPointerDownHandler, IBeginDragHandler, IEndDragHandler, IDragHandler
{
    private RectTransform rectTransform;
    private CanvasGroup canvasGroup;

    private void Awake()
    {
        rectTransform = GetComponent<RectTransform>();
        canvasGroup = GetComponent<CanvasGroup>();
    }
    public void OnBeginDrag(PointerEventData eventData)
    {
        Debug.Log("OnBeginDrag");
        canvasGroup.alpha = .6f;
        canvasGroup.blocksRaycasts = false;
    }

    public void OnDrag(PointerEventData eventData)
    {
        Debug.Log("OnDrag");
        rectTransform.anchoredPosition += eventData.delta; 
    }

    public void OnEndDrag(PointerEventData eventData)
    {
        Debug.Log("OnEndDrag");
        canvasGroup.alpha = 1f;
        canvasGroup.blocksRaycasts = true;
    }

    public void OnPointerDown(PointerEventData eventData)
    {
        Debug.Log("OnPointerDown");
    }

}

```

