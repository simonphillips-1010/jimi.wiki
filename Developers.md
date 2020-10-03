

# **Triggers**

def check(self):

check function returned data structure

self.result["events"] - list of dictionaries containing the individual event data to be passed over a flow

self.result["plugins"]["<pluginName>"] - Other data that you want to be accessible over a flow 

# **Actions**

def run(self,data,persistentData,actionResult):

data - a copy of the currently defined data passed along the flow - cant only contain standard json supported data types

persistentData - Data that is passed throughout a flow i.e. is not a copy per flow item, persistentData cant contain any type of object or data

actionResult - What is returned to the flow and added to data for the next flow object to use


## Example of required actionResult:

actionResult["result"] = True

actionResult["msg"] = "External file executed"

actionResult["rc"] = 0