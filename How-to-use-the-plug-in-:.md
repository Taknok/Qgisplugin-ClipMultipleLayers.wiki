# How to use the plug in : 
To use the same project : https://github.com/Taknok/Qgisplugin-ClipMultipleLayers/tree/master/example

1. Create a polygon layer used as mask to cut the other layers:
<img alt="Intial state of project" src="https://github.com/user-attachments/assets/901de9b8-7c20-4def-a689-845476d51e03" />

2. Start the plugin (2 options):
<img alt="Start the plugin" src="https://github.com/user-attachments/assets/7ce00721-b354-406f-a80a-043b972266f4" />

3. Default selection is based on visibility of object:
<img alt="Interface dialogue of the plugin" src="https://github.com/user-attachments/assets/f15c0d3f-a611-4a39-90f6-57983f556483" />

4. Result:
<img alt="Layers cut by plugin" src="https://github.com/user-attachments/assets/f5e44162-0338-4bda-8fbc-e36e8dff034b" />

# Errors:
## 1. `Multi Type format error`
When trying to "convert" a layer with mixed data type into a format that doesn't support it, an error "Multi Type format error" may be returned by QGis.