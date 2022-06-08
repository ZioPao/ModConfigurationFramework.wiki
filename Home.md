![](https://i.imgur.com/ogfdO06.png)
***

# Mod Configuration Framework
## Setup
Fairly easy to setup. You've got to do this. Example from Better Death Reactions.





	

		MCF_SettingsManager mcfSettingsManager = MCF_SettingsManager.GetInstance();
		const string bdrFileNameJson = "BDR_Settings.json";
		const string BDR_MOD_ID = "596CE5149F3F702A";				//it's probably possible to get this in a better way but ok
		map<string, ref VariableInfo> variablesMap = new map<string, ref VariableInfo>();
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
			mcfSettingsManager.GetJsonManager(BDR_MOD_ID).SetupUserFriendlyVariableNames(variablesMap);		//slow and inefficient but it works for now
		}

		defaultMainDamping = bdrSettings.Get("defaultMainDamping").ToFloat();
		defaultSecondaryDamping = bdrSettings.Get("defaultSecondaryDamping").ToFloat();
		defaultSecondaryDamping = bdrSettings.Get("modifiedSecondaryDamping").ToFloat();
		modifiedSecondaryDamping = bdrSettings.Get("modifiedSecondaryDampingWhileMoving").ToFloat();
		modifiedMassFastDeath = bdrSettings.Get("modifiedMassFastDeath").ToFloat();
		activateHitImpact = bdrSettings.Get("activateHitImpact").ToInt();
		Print("BDR: Loaded Settings");`