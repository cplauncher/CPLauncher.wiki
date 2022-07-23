Let's create new workflow that will show you a list of applications similar to "Add or remove applications" window in Windows

I will use Python as a scripting language to implement application information extraction logic.
At first create the empty workflow and add the following blocks

![image](https://user-images.githubusercontent.com/105439874/172256854-e4abf432-9e36-438e-8126-4462d68796b7.png)

In **Keyword** block I set **"keyword"** field to **"Uninstall"**

The **External Script** block is pretty complex and have the following data:

**Application Path**: **python ${scriptFilePath}**

Set "**Capture Output**"

Script:

    from winreg import *
    import errno
    import shutil

    isAppCache = {}


    def get_icon(regexKey):
        try:
            displayIcon = QueryValueEx(regexKey, "DisplayIcon")[0]
            return "fileicon://" + displayIcon
        except OSError:
            return "icon://help"


    def readPrograms(hive, keyPath, flag):
        key = OpenKey(hive, keyPath, 0, KEY_READ | flag)
        childrenCount = QueryInfoKey(key)[0]
        result = []

        for i in range(childrenCount):
            try:
                asubkey_name = EnumKey(key, i)
                asubkey = OpenKey(key, asubkey_name)
                display_name = QueryValueEx(asubkey, "DisplayName")[0]
                uninstall_string = QueryValueEx(asubkey, "UninstallString")[0]
                icon = get_icon(asubkey)
                result.append({"uninstall": uninstall_string, "title": display_name, "icon": icon})
            except OSError as e:
                if e.errno == errno.ENOENT:
                    # DisplayName or UninstallString doesn't exist in this skey
                    pass
        return result


    def is_app(cmd):
        global isAppCache
        if cmd in isAppCache:
            return isAppCache[cmd]
        result = shutil.which(cmd)
        result = False if result is None else True
        isAppCache[cmd] = result
        return result


    def prepare_cmd_string(cmd):
        if (" " in cmd) and not (cmd.startswith('"')):
            part = cmd.split(" ")[0]
            if is_app(part):
                return cmd
            else:
                return '"'+cmd+"'"
        return cmd


    result1 = readPrograms(HKEY_LOCAL_MACHINE, "Software\\Microsoft\\Windows\\CurrentVersion\\Uninstall", 0)
    result2 = readPrograms(HKEY_LOCAL_MACHINE, "Software\\Microsoft\\Windows\\CurrentVersion\\Uninstall", KEY_WOW64_64KEY)
    result3 = readPrograms(HKEY_CURRENT_USER, "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall", 0)
    result4 = readPrograms(HKEY_CURRENT_USER, "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall", KEY_WOW64_64KEY)
    visitedApp = set()

    print("`~`id`~`|`~`text`~`|`~`description`~`|`~`icon`~`")
    for app_data in result1 + result2 + result3 + result4:
        uninstall_string = app_data["uninstall"]
        uninstall_string = prepare_cmd_string(uninstall_string)
        title = app_data["title"]
        icon = app_data["icon"]
        if not (uninstall_string in visitedApp):
            print("`~`%s`~`|`~`%s`~`|`~`App to remove`~`|`~`%s`~`" % (uninstall_string, title, icon))
        visitedApp.add(uninstall_string)



**Selector** block should have **${input}**
And the latest block should have **${input}** in **Application Path**

After saving the workflow you can toggle the launcher and type "Uninstall" and press <Enter>

After small delay you will see the selector with list of applications

![image](https://user-images.githubusercontent.com/105439874/172258303-07c25753-f576-48df-a339-cd12647d9f28.png)
