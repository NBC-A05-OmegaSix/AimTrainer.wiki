# 📌 GameManager

## 🎇 Managed by 김도현
- Unity 게임에서 게임의 시작, 종료, 재시작 등 게임 흐름을 담당하는 역할을 합니다.

## 💻Code
<details>
<summary>GameManager.cs</summary>
<pre><code>
using UnityEngine;

public class GameManager : Singleton<GameManager>
{
    public GameObject mainMenu;
    public GameObject resultUI;

    void Start()
    {
        AudioManager.Instance.PlayBGM(0, true);
        Time.timeScale = 1;
        mainMenu.SetActive(false);
        resultUI.SetActive(false);
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.F1))
        {
            AudioManager.Instance.PlayBGM(0, false);
            ToggleMainMenu();
        }
        GameObject[] targets = GameObject.FindGameObjectsWithTag("Target");
        if (targets.Length == 0)
        {
            Time.timeScale = 0;
            ShowResultUI();
        }
    }

    void ToggleMainMenu()
    {
        mainMenu.SetActive(!mainMenu.activeSelf);

        if (mainMenu.activeSelf)
        {
            Time.timeScale = 0f;
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
        }
        else
        {
            Time.timeScale = 1f;
            Cursor.lockState = CursorLockMode.Locked;
            Cursor.visible = false;
        }
    }
    void ShowResultUI()
    {
        AudioManager.Instance.PlayBGM(0, false);
        resultUI.SetActive(true);
        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
    }
}
</code></pre>