# PoliticsAndJava provides an assortment of hooks and events for you to use and take advantage of.
## All the hooks call their listeners when run() is called on them, so you can put them in a timer or queue them in an executor, you are required to keep the hook running, everything else is auto-managed. When they call their listeners, they will provide the most recent instance of the object of that type.
### [AllianceCreateHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/AllianceCreateHook.java) 
Calls when an alliance is created
### [AllianceDeleteHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/AllianceDeleteHook.java) 
Calls when an alliance is deleted
### [AllianceJoinHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/AllianceJoinHook.java) 
Calls when a nation joins an alliance
### [AllianceLeaveHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/AllianceLeaveHook.java) 
Calls when a nation leaves an alliance
### [ArrayHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/ArrayHook.java) 
Calls when the provided array has changed
### [AttackHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/AttackHook.java) 
Calls when an attack is made in a war
### [GameJoinHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/GameJoinHook.java) 
Calls when a player creates a new nation
### [ListHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/ListHook.java) 
Calls when the list changes (new instance each time required)
### [NationDeleteHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/NationDeleteHook.java) 
Calls when a nation deletes itself
### [TradeHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/TradeHook.java) 
Calls listeners with most recent trade data
### [VarietyHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/VarietyHook.java) 
Calls listeners using multiple providers
### [WarDecHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/WarDecHook.java) 
Calls when a new war is declared
### [WarEndHook](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/hooks/WarEndHook.java) 
Calls when a war ends
