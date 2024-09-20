In this page we try to cover potential data sources and what options for integration can be explored independently.
Following sections cover different ways that data is provided.

## Data is provided as service

If the service is supported as described in the [Resource section](#resource) a branch can be created in the [catalog repository](https://github.com/eurodatacube/eodash-catalog/) adding a yaml file as described in the wiki. Assets linked in the yaml file need to be added to the 
[assets repository](https://github.com/eurodatacube/eodash-assets).

As quick non extensive reference here is a list with examples yaml files:
* Dataset available through SentinelHub - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N1_SO2.yaml)
* Dataset available through WMS (with time dimension) - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N1_NO2_jaxa.yaml)
* Dataset available through VEDA (NASA) - [example for tiles](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/NLK_lake_aral.yaml); [example for cogs](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N2_CO2_diff.yaml)
* Data available through GeoDB in eodash format - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/GGI_N2O.yaml)
* Data available through XCube Server - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/ESDL_Hydrology_SM.yaml)
* Data available through Marine Copernicus Data Store - [example](https://github.com/gtif-cerulean/catalog/blob/main/collections/TOPAZ4_P1D_SITHICK.yaml)

## Data is provided raw
If the data is not provided through a service but is accessible publicly and is small or in cloud optimized format and allows cross origin requests, integration can potentially be done by EOX and can be discussed.
If one of these points does not apply the data needs to be copied (potentially reprocessed) and hosted through a supported service. Afterwards it can be integrated as any other supported endpoint.

## Integration testing
In order to independently test data integration following steps can be done.
1. Create a branch in the [catalog repository](https://github.com/eurodatacube/eodash-catalog/) where the new collection yaml has been added
2. Add the collection file name (without extension) to the [corresponding catalog definition](https://github.com/eurodatacube/eodash-catalog/tree/main/catalogs)
3. Make sure any referenced assets have been added to the [assets repository](https://github.com/eurodatacube/eodash-assets)
4. Create a pull request for the branch where the pull request text is (a space separated list) of the filename(s) (without extension) for the collections to be tested. For example for [ESA SO2](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N1_SO2.yaml) and [VEDA cogs](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N2_CO2_diff.yaml) it would be `N1_SO2 N2_CO2_diff`
5. Check the automatic action was triggered and runs through successfully (it is referenced in the pull request but can also be found in the [Actions](https://github.com/eurodatacube/eodash-catalog/actions) page.
6. Go to the staging or testing dashboard instance where you want to test the integration and add `?catalog=<branch_name>` to the url. <branch_name> being the name you gave to the branch. For example `https://testing-instance.eox.at/?catalog=integrationtest`.
7. If all looks as expected request EOX to merge the pull request