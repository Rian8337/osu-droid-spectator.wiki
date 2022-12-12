The spectator client is a web-based application which you can access [here](actually_insert_link_lol). To get it to work, you need to open a multiplayer room using `/multiplayer create` first.

Once you open the application, you will be prompted to enter the ID of the multiplayer room:

![image](https://user-images.githubusercontent.com/52914632/207051065-9e860fea-7e63-4f8f-96c8-3a742c3069bc.png)

After entering the multiplayer room, you will be greeted with the following UI:

![image](https://user-images.githubusercontent.com/52914632/207062568-59fc30aa-bfde-49f9-bf3c-d32355e1dbbc.png)

This UI informs that the room has not picked a beatmap yet. Once the room host selects a beatmap, the spectator client will use the existing beatmap cache or download it from Sayobot. Keep in mind that not every beatmap is available in Sayobot, in which case you'll need to load the beatmapset manually.

Once players start playing, the spectator client will automatically attempt to sync players' gameplay. Make sure to press the play button that appears in the screen, otherwise the spectator client will not play!

This cycle will repeat until the room is closed, in which case the spectator client will prompt you to enter a room ID again.