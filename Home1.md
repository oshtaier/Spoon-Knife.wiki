Welcome to the Spoon-Knife wiki!


| Method    | Fix payload   | Fix path      | Transform to search |
| --------- | ------------- | ------------- | ------------------- |
| ActivationKey.add_subscriptions  | Done  | Not needed  | Not needed        |
| ActivationKey.content_override  | Done  | Not needed  | Not needed        |
| AbstractDockerContainer.power  | Done  | Already using best one  | Not needed        |
| AbstractDockerContainer.logs  | Done  | Already using best one  | Not needed        |
| ContentViewVersion.promote  | Done  | Not needed  | Not needed        |
| ContentView.publish  | Done  | Not needed  | Not needed        |
| ContentView.set_repository_ids  | Done  | Seems good enough  | Not needed        |
| ContentView.available_puppet_modules  | Not needed  | Not needed  | Not needed        |
| ContentView.add_puppet_module  | Done  | Doesn't make sense to create module like 'Content view puppet modules' as it will make path even worse  | Not needed        |
| ContentView.copy  | Done  | Not needed  | Not needed        |
| ForemanTask.poll  | Seems as internal method that shouldn't be changed  | Doesn't have  | Not needed        |
| Organization.subscriptions  | Not needed  | **Required**, but we don't have proper API paths for all subscription methods  | Doesn't seem as redundant method        |
| Organization.upload_manifest  | Done  | **Required**, but we don't have proper API paths for all subscription methods  | Not needed        |
| Organization.delete_manifest  | Not needed  | **Required**, but we don't have proper API paths for all subscription methods  | Not needed        |
| Organization.refresh_manifest  | Not needed  | **Required**, but we don't have proper API paths for all subscription methods  | Not needed        |
| Organization.sync_plan  | Done  | **Required**, but we don't have proper API paths for all subscription methods  | Not needed        |
| Organization.list_rhproducts  | Should be removed entirely  | Should be removed entirely  | Done        |



| First Header  | Second Header | First Header  | Second Header |
| ------------- | ------------- | ------------- | ------------- |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
