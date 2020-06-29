1. Login to jimi
2. Navigate to "Administration" -> "Object Editor"
3. Click "conduct"
4. Click "Create Object"
5. Set a name and change enabled from "false" to "true"
6. Press "control+s" to save the page
7. Refresh jimi within your browser
8. Navigate to "Conducts Editor" -> "<Name Of your Conduct>"
9. Press the "+" within the top right
10. Select "trigger" press "Create"
11. Double click on the object that was added to your page
12. Set a name
13. Set a schedule for running the trigger this can be in the following example formats: 1-5s, 60s, cron ( for the example use 10s )
14. Click log and enabled
15. Press Save
16. Press the "+" within the top right
17. Select "action" press "Create"
18. Drag the object away from the trigger
19. Double click the object and set a name, and enable log then press "control+s"
20. Select the trigger, hold down the c key and then click the action a link should be formed 
21. Wait 60 seconds so that the jimi_core system detects the change
22. Navigate to "Audit"

If all has gone well you should see your trigger running and the action being called. Your now ready to build a real flow with real objects. - Remember to download and install the plugins you require in order to enable the actions and triggers you want to use. 