Template Resources are [Data Package Resources](https://github.com/clarity-h2020/data-package/wiki/Creating-a-Data-Package#resources) that contain [references(service paths)](https://github.com/clarity-h2020/data-package/wiki/Creating-a-Data-Package#references) with parametrisable URIs. This means, URIs of such resources contain variables like `${time_period}` that are replaced by actual values taken from the **selected Scenario** in CSIS:

![grafik](https://user-images.githubusercontent.com/1788226/74533188-494d0e80-4f31-11ea-8fcf-84f351a9b942.png)

This means, instead of creating distinct resources for each time period and emissions scenario, only one *Template* Resources with URI parameters `${time_period}` and `${emissions_scenario}` has to be created created.


