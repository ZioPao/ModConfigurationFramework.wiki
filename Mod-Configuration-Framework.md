![](https://i.imgur.com/OO2j6wx.png)
***
# Setup
The framework is still really early in development, and I hope to make it better in due time. For now, the setup is fairly bloated and needs to be manually done by the mod developer. First things first, you need to download the mod from the workshop and add it as a dependency to your mod. Let's take a look at an example for its implementation from one of my mods, Better Death Reactions:

	MCF_SettingsManager mcfSettingsManager = MCF_SettingsManager.GetInstance();
	const string bdrFileNameJson = "BDR_Settings.json";
	const string BDR_MOD_ID = "596CE5149F3F702A";				
	OrderedVariablesMap variablesMap = new OrderedVariablesMap();
	
	// Composed by the name of the variable, and a VariableInfo struct which contains an user friendly name of the variable and its default value.
	variablesMap.Set("defaultMainDamping", new VariableInfo("Default Base Damping", "0.00000001"));
	variablesMap.Set("defaultSecondaryDamping", new VariableInfo("Default Secondary Damping", "0.1"));
	variablesMap.Set("modifiedSecondaryDamping", new VariableInfo("Modified Secondary Damping", "1.0"));
	variablesMap.Set("modifiedSecondaryDampingWhileMoving", new VariableInfo("Modified Secondary Damping While Moving", "0.75"));
	variablesMap.Set("modifiedMassFastDeath", new VariableInfo("Modified Mass with headshots", "0.297619"));
	variablesMap.Set("activateHitImpact", new VariableInfo("Activate Physical Hit on Impact", "1"));		
	
	
	
	if (!mcfSettingsManager.GetJsonManager(BDR_MOD_ID))
	{
		
		Print("BDR: Preparing MCF");
		bdrSettings = mcfSettingsManager.Setup(BDR_MOD_ID, bdrFileNameJson, variablesMap);
	}
	else if (!bdrSettings)
	{
		Print("BDR: Loading settings");
		bdrSettings = mcfSettingsManager.GetModSettings(BDR_MOD_ID);
		mcfSettingsManager.GetJsonManager(BDR_MOD_ID).SetUserHelpers(variablesMap);	//Set the correct names in the menu, also the ordering	
	}
	
	// Set the local config variables. You can update them in some event to change stuff in real time.
	defaultMainDamping = bdrSettings.Get("defaultMainDamping").ToFloat();
	defaultSecondaryDamping = bdrSettings.Get("defaultSecondaryDamping").ToFloat();
	defaultSecondaryDamping = bdrSettings.Get("modifiedSecondaryDamping").ToFloat();
	modifiedSecondaryDamping = bdrSettings.Get("modifiedSecondaryDampingWhileMoving").ToFloat();
	modifiedMassFastDeath = bdrSettings.Get("modifiedMassFastDeath").ToFloat();
	activateHitImpact = bdrSettings.Get("activateHitImpact").ToInt();
	Print("BDR: Loaded Settings");

`MCF_SettingsManager` is the main interface you're gonna use. It's a static class which manages all the mods compatible with it. 
After you use `MCF_SettingsManager.GetInstance()`, you can setup it. 

To make it work, you'll need to fill an `OrderedVariablesMap` object which contains all the info needed. These infos are:
1. Variable Name
2. Variable User Friendly Name (will be shown in the menu)
3. Variable default value

All these parameters are strings. You'll need to cast them to whatever value they were originally later, after you've setup the `MCF_SettingsManager` and you've acquired the Json in a `map<string, string>` variable (in this example, it's `bdrSettings`). 

# In game Menu
If you setup everything correctly, when your script starts the framework is gonna create an item for your mod. If the mod didn't trigger it, it won't show anything. That entirely depends WHERE you setup MCF. If you set it up, for example, in a modded script that triggers only when you do something specific, then the mod listing will be added **ONLY AFTER** you actually do that specific something. The better approach would be to setup MCF at the earliest (for example, at the start of the gamemode) to have the settings already in at the start of the game.

# Known Issues
By default, when you're working on the Workbench, the json containing all your mod settings will be saved to the root folder of your mod. That won't work in the real game, and it'll break stuff, since normally jsons are saved in your profile folder. For now, you'll have to delete the generated json in the root folder of the mod before publishing it since it can conflict with the one in the profile, making MCF unrelieable. A fix is planned.
