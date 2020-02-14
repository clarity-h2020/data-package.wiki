Template Resources are [Data Package Resources](https://github.com/clarity-h2020/data-package/wiki/Creating-a-Data-Package#resources) that contain *multiple* [references(service paths)](https://github.com/clarity-h2020/data-package/wiki/Creating-a-Data-Package#references) with parametrisable URIs. This means, URIs of such resources contain variables like `${time_period}` that are replaced by actual values taken from the *selected scenario* in CSIS:

![grafik](https://user-images.githubusercontent.com/1788226/74533188-494d0e80-4f31-11ea-8fcf-84f351a9b942.png)

Instead of creating distinct resources for each time period and emissions scenario, only one *Template* Resources with URI parameters `${time_period}` and `${emissions_scenario}` has to be created.

The Template Resource [Consecutive wet-days ](https://csis.myclimateservice.eu/node/2197/) for example, contains **two** references: one for [ENSMEAN](https://csis.myclimateservice.eu/node/2318) and for [ENSSTD](https://csis.myclimateservice.eu/node/2319). Additionally, those references contains template URIs with variables for `${emissions_scenario}` and `${time_period}`. The template URI of [Consecutive wet days ENSMEAN](https://csis.myclimateservice.eu/node/2318) looks like:

![grafik](https://user-images.githubusercontent.com/1788226/74535629-84057580-4f36-11ea-8d16-45c3e4377a8f.png)

The property `type = @mapview:ogc:wms` indicates, that this particular URI is understood by the [Map Component](https://github.com/clarity-h2020/map-component), thus a respective layer will be shown on the map. Variables in the URI are replaced by the respective values (e.g. `time_period = 20110101-20401231`) taken from the *selected scenario*.

So why is `ENSMEAN` and `ENSSTD` and not part of the template URI, e.g. by including a third variable `{$ensemble}`? 


By defining one Template Resources, map layers for 



