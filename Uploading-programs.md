Use [Save Program](#save-program) to write files locally. [Remote Connection](#remote-connection-component) sends requests to a controller or a host. Check the installed Robots version and the destination before connecting any triggers.

> **UR** · With a plain hostname or IP, **Upload sends the script for immediate execution**. For file transfer, use an [SFTP address](#ur).
>
> **Still using Robots 2.4.6?** [Read the remote connection warnings](#remote-connection-in-246). ABB uploads can delete the wrong task’s program, and UR or Franka can run an earlier program.

## Save program

1. Resolve **Errors** and review **Warnings** on **Create Program**. Choose a program name and a dedicated destination folder.
2. Use the **Program** from **Create Program** or, if you edited the generated text, from [Custom Code](Components#custom-code). Connect it to [Program Files](Components#program-files) to preview relative paths and contents.
3. Connect the same program and **Folder** to **Save Program**. **Each recomputation can overwrite matching files.** Disable the component or disconnect the folder before making manual edits.
4. Review the [complete file set](Manufacturer-support#summary), including any data files and subprograms. Check the starting pose, tools, work frames, I/O, speeds, and zones against the cell.

**Remote Connection** takes a program from Grasshopper. Editing a file on disk won’t change what the component sends. Robots simulates the original targets and cannot verify edits to controller code.

## Remote Connection component

Connect the intended **Program** and set **IP**. For UR, the address also selects the transfer method. Use a separate Grasshopper **Button** for **Upload**, **Play**, and **Pause**. A toggle left on can repeat an action whenever the definition recomputes.

Trigger one action at a time. Check **Log** and verify the controller state before the next action.

| Destination | Upload | Play | Pause |
| --- | --- | --- | --- |
| [ABB](#abb) | Copies files and, in Auto mode, requests replacement on `T_ROB1` | Requests a RAPID start or resume | Requests a stop at an instruction |
| [UR hostname or IP](#ur) | Sends a script for immediate execution | Requests resume | Requests pause |
| [UR SFTP address](#ur) | Copies a `.urp` file and asks the dashboard to load it | Starts the loaded program | Requests pause |
| [Franka SSH address](#franka-emika) | Copies the generated Python file | Runs the uploaded file on the host | Requests cancellation of the SSH command |

**Pause** is a software request. Use the cell’s approved procedure for stopping equipment. A successful copy alone does not confirm which program is loaded or running.

## ABB

> If you use [Robots 2.4.6](#remote-connection-in-246), avoid remote upload. Use **Save Program** and your normal controller transfer procedure.

The bundled helper runs on 64-bit Windows with the .NET 10 runtime and ABB PC SDK for .NET 10. It looks for the SDK in `C:\Program Files (x86)\ABB\SDK\PCSDK 2026\net10.0`. If the SDK is installed elsewhere, set `ROBOTS_ABB_PCSDK_DIR` to the directory containing `ABB.Robotics.Controllers.PC.dll` before starting Rhino.

**Enter the controller IP explicitly.** An empty input selects the first controller discovered by the helper. Remote upload supports one RAPID task, `T_ROB1`.

- In manual mode, **Upload** only copies the files.
- In Auto mode, Robots selects `T_ROB1` by name and requests program replacement. Verify the task and the loaded program on the controller.

**Play** requires Auto mode and motors on. Check the active tasks and controller permissions. The helper reports rejected starts. See ABB's [RAPID program loading guide](https://developercenter.robotstudio.com/api/pcsdk/articles/Manual/Using-the-PC-SDK/Rapid-domain/Working-with-RAPID-modules-and-programs.html) and [start results](https://developercenter.robotstudio.com/api/pcsdk/api/ABB.Robotics.Controllers.RapidDomain.StartResult.html).

## UR

Choose the address format **before** clicking **Upload**. The following examples use documentation addresses. Replace them with the intended host.

- `192.0.2.10` or a plain hostname selects the secondary client interface on port `30002`. **Upload sends the script to run**. **Play** sends a resume request.
- `sftp://192.0.2.10/programs` transfers a `.urp` file over SFTP on port `22` and sends a dashboard load request on port `29999`. Check the response for the intended file. Use **Play** separately only after verifying the loaded program.

With SFTP, if **Upload** and **Play** are triggered together, Robots skips **Play** when the transfer fails or the dashboard does not confirm the requested file.

## Franka Emika

Use an SSH address such as `ssh://192.0.2.20/programs`. This is the host that runs Python and the [selected Franka library](Manufacturer-support#franka-emika). It needs access to the robot and permission to run the uploaded script with `sudo`.

**Play** runs the uploaded file. A failed upload or host change clears the previous selection. Upload again and verify the file on the intended host before using **Play**.

**Pause** requests cancellation of the SSH command. Check the actual state on the host and controller.

## SSH and SFTP addresses

Use `sftp://` for UR file transfer and `ssh://` for Franka. Omit the port or specify `22`. The remote folder must already exist. If you omit it, Robots uses `/programs`.

For a custom login, put both the username and password between the scheme and host in the form `user:password@`. URL-encode reserved characters in those fields. Keep credentials out of saved definitions, screenshots, and issue reports.

## Manual transfer notes

For other controllers, save the complete file set and transfer it using the vendor's normal workflow. Validate it on the controller before any physical run. For a failed remote request, see [Troubleshooting](Troubleshooting#remote-upload-does-not-work).

## Remote Connection in 2.4.6

These issues were fixed in 2.5.0. If you still use 2.4.6, check the following before connecting.

- **ABB** · Avoid remote upload. In Auto mode the [helper deletes the first task’s program](https://github.com/visose/Robots/blob/2.4.6/src/Robots.AbbRemote/PcSdkAbbClient.cs#L164-L176) before loading its replacement. That task may differ from `T_ROB1`. The helper can also [report a start the SDK rejected](https://github.com/visose/Robots/blob/2.4.6/src/Robots.AbbRemote/PcSdkAbbClient.cs#L220-L232).
- **UR** · Triggering **Upload** and **Play** together can [start the previous program](https://github.com/visose/Robots/blob/2.4.6/src/Robots/Manufacturers/UR/RemoteUR.cs#L67-L96) after a failed transfer or load. Verify the loaded file before using **Play**.
- **Franka** · A failed upload or change of host can [leave the previous filename selected](https://github.com/visose/Robots/blob/2.4.6/src/Robots/Manufacturers/Franka/RemoteFranka.cs#L43-L101). Verify the file and host before using **Play**.
- **SSH and SFTP** · Encoded characters can be read literally and a malformed address can appear in the log. Remove credentials before sharing logs.
