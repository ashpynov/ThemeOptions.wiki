
## Content.GameControllerHoldCommand

This command may be used to define different commands to short and long press of gamepad button

Due to the Command may have only one parameter Array of 2 <Button> is used to specify Command and CommantParameter if needed:

Warning: Usage of commands require to use Binding Proxy (from Playnite namespace)

```xml
<Grid.Resources>
    <p:BindingProxy x:Key="MAIN_Commands" Data="{Binding}" />
    <p:BindingProxy x:Key="THEMEOPTIONS_Commands" Data="{Binding Content, ElementName=ThemeOptions_Command}" />
</Grid.Resources>
<Grid.InputBindings>
    <pin:GameControllerInputBinding
        Button="Back"
        Command="{Binding Content.GameControllerHoldCommand, ElementName=ThemeOptions_Command}">
        <pin:GameControllerInputBinding.CommandParameter>
            <x:Array Type="{x:Type Button}">
                <Button
                    Command="{Binding Data.OpenMainMenuCommand, Source={StaticResource MAIN_Commands}}"
                />
                <Button
                    Command="{Binding Data.TouchTag, Source={StaticResource THEMEOPTIONS_Commands}}"
                    CommandParameter="FILTER_Show"/>
            </x:Array>
        </pin:GameControllerInputBinding.CommandParameter>
    </pin:GameControllerInputBinding>
<Grid.InputBindings>

```