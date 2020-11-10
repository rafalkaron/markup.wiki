*You can only run executable macOS scripts.*

### Before you begin
* If needed, download a macOS script that you want to run.
### Procedure
1. Open the **Terminal** by doing the following:
    1. Press **Cmd** and **Space**.
    1. Enter `terminal.app`
    1. Press **Enter**.
1. At the prompt, enter `chmod 755 *<script_filepath>*`. 
**Where:** *<script_filepath>* is the path to the script that you want to make executable.  
**Tip:** You can drag-and-drop a file into the **Terminal** window to quickly enter its file path. ![Dragging and Dropping Files into Terminal](https://github.com/rafalkaron/Klipps/blob/master/media/docs/chmod%20755.gif)
**Example:** `chmod 755 /users/*<your_user_name>*/Downloads/<script>`

### Next steps
1. To run the script, double-click the script that you made executable.
1. If needed, accept every security prompt. See [Accepting macOS Script Security Prompts](https://github.com/rafalkaron/ModestHost/wiki/Accepting-macOS-Script-Security-Prompts).

### Troubleshooting
1. If the script still does not run, at the prompt, enter `xattr -rc <script_filepath>`. 
**Where:** *<script_filepath>* is the path to the script that you want to make executable.  
**Example:** `chmod 755 /users/*<your_user_name>*/Downloads/<script>`
2. To run the script, double click the script that you made executable.
1. If needed, accept every security prompt. See [Accepting macOS Security Prompts](https://github.com/rafalkaron/ModestHost/wiki/Accepting-macOS-Security-Prompts).