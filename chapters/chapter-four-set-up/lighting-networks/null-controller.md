# NULL Controller

## NULL Controller

NULL controller type is used to generate channel blocks with no physical hardware or controller. This type of controller is used in setups, where the sequence output will not be used by xLights as a show player, but output data to be used for playback on a standalone controller.

![The settings of a NULL controller called P5 Panel](<../../../.gitbook/assets/controllers-null-settings.png>)

There could be large matrices to be implemented via P10 or P5 panels running off a BeagleBone Black controller. A null output can reserve a huge number of channels, but does not actually output anything, even if **Output to Lights** is on. A model can still be sequenced as normal and viewed on all the windows just as any other output.

A NULL controller has no ports, so it can't be opened in the Visualiser.

### Channels

Number of channels of the null controller. It defaults to 512 channels but can be changed to a larger number, up to 100,000,000 (1,000,000 on the iPad).

When **Auto Layout Models** and **Auto Size** are ticked, xLights sets the number of channels itself, from the models on the controller.

### Adding Controller

![The Add menu with Add NULL highlighted](<../../../.gitbook/assets/controllers-add-menu-null.png>)

On the **Controllers** page of the **Layout** tab, click **Add** and choose **Add NULL**. Then select the new controller in the list and set **Channels** to the number of channels to be reserved. On the iPad, tap **+** and choose **Null**.
