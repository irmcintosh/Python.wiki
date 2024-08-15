## GitHub Wiki: Straight Line Diagram Tool Implementation

### Overview
This wiki provides a comprehensive guide to the implementation of the Straight Line Diagram (SLD) tool using Python and ArcPy. The tool is designed to generate horizontal linear features and horizontal events from route data, useful in transportation and infrastructure analysis.

### Table of Contents
- [Introduction](#introduction)
- [Requirements](#requirements)
- [Parameters](#parameters)
- [Implementation](#implementation)
- [Usage](#usage)
- [Example](#example)
- [License](#license)

### Introduction
The Straight Line Diagram (SLD) tool consists of two main components:
1. **Generate Horizontal Routes**: Creates horizontal linear features based on input route data.
2. **Generate Horizontal Route Events**: Creates horizontal events from input route and event data.

### Requirements
- Python 3.x
- ArcPy (part of ArcGIS Pro)
- Spatial Analyst Extension for ArcGIS Pro

### Parameters
The SLD tool requires the following parameters:

#### Generate Horizontal Routes
- **input_lrs_route**: Input LRS Route Feature Layer (Polyline).
- **input_field_fromMeas**: (Optional) From-Measure Field.
- **input_field_toMeas**: (Optional) To-Measure Field.
- **output_sld_name**: Output GDB SLD Name.
- **input_bool_measSource**: Use measure values from data source (Boolean).
- **input_route_id**: Route Identifier Field.

#### Generate Horizontal Route Events
- **input_sld_route**: Input Route SLD Feature Layer (Polyline).
- **input_sld_rid_field**: Route Identifier Field.
- **input_event_type**: Event Type (Point or Line).
- **input_event_lyr**: Input Event Layer.
- **input_event_rid_field**: Route Identifier Field in Event Layer.
- **input_event_pMeas_field**: (Optional) Point Event Measure Field.
- **input_event_fMeas_field**: (Optional) Line Event From-Measure Field.
- **input_event_tMeas_field**: (Optional) Line Event To-Measure Field.
- **input_event_locError**: Generate a field for locating errors (Boolean).

### Implementation

#### Main Script

```python
import arcpy, os
import arcpy.conversion
import arcpy.da
import arcpy.management
from time import sleep

arcpy.env.overwriteOutput = True

def _getCatalogPath(input_feature_layer) -> dict:
    """
    Private function that returns feature data source path.
    """
    des = arcpy.Describe(input_feature_layer)
    des_dict = {'dir': des.path, 'base': des.name, "full": os.path.join(des.path, des.name)}
    return des_dict

def _get_spatial_reference(feature_class) -> dict:
    """
    Private function to get the spatial reference and returns a dictionary.
    """
    try:
        desc = arcpy.Describe(feature_class)
        spatial_ref = desc.spatialReference
        return {'sr': spatial_ref, 'mt': spatial_ref.MTolerance, 'mr': spatial_ref.MResolution}
    except Exception as e:
        print(f"Error reading spatial reference: {e}")
        return None

def _get_current_project_folder():
    """
    Private function returns the current project workspace.
    """
    aprx = arcpy.mp.ArcGISProject("CURRENT")
    project_path = aprx.filePath
    project_folder = arcpy.os.path.dirname(project_path)
    return project_folder

def _copy_domain(source_fc, target_fc, workspace):
    source_domains = arcpy.da.ListDomains(source_fc)
    domain_dict = {domain.name: domain for domain in source_domains}
    source_fields = arcpy.ListFields(source_fc)

    for field in source_fields:
        if field.domain:
            domain_name = field.domain
            domain = domain_dict[domain_name]
            target_domains = arcpy.da.ListDomains(target_fc)
            target_domain_names = [d.name for d in target_domains]

            if domain_name not in target_domain_names:
                if domain.domainType == 'CodedValue':
                    arcpy.management.CreateDomain(arcpy.env.workspace, domain_name, domain.description, domain.type, 'CODED')
                    for code, value in domain.codedValues.items():
                        arcpy.management.AddCodedValueToDomain(arcpy.env.workspace, domain_name, code, value)
                elif domain.domainType == 'Range':
                    arcpy.management.CreateDomain(arcpy.env.workspace, domain_name, domain.description, domain.type, 'RANGE')
                    arcpy.management.SetValueForRangeDomain(arcpy.env.workspace, domain_name, domain.range[0], domain.range[1])

            arcpy.management.AssignDomainToField(target_fc, field.name, domain_name)

def _find_shape(words) -> list:
    import re
    """
    Private function that searches for SHAPE field and returns matches as a list.
    """
    pattern = re.compile(r"\bSHAPE\b", re.IGNORECASE)
    return [word for word in words if pattern.search(word)]

def _find_SL(words) -> list:
    import re
    """
    Private function that searches for Shape__Length field and returns matches as a list.
    """
    pattern = re.compile(r"\Shape__Length\b", re.IGNORECASE)
    return [word for word in words if pattern.search(word)]

def _extract_alphanumeric(text):
    import re
    pattern = re.compile(r'[a-zA-Z0-9]+')
    matches = pattern.findall(text)
    result = ''.join(matches)
    return result

class Toolbox:
    def __init__(self):
        """Define the toolbox (the name of the toolbox is the name of the .pyt file)."""
        self.label = "StraightLineDiagram"
        self.alias = "SLD"
        self.tools = [GenerateHorizontalRoute, GenerateHorizontalRouteEvent]

class GenerateHorizontalRoute:
    def __init__(self):
        """Define the tool (tool name is the name of the class)."""
        self.label = "1) Generate Horizontal Routes"
        self.description = "This GP tool generates horizontal linear features"

    def getParameterInfo(self):
        """Define the tool parameters."""
        params0 = arcpy.Parameter()
        params0.name = 'input_lrs_route'
        params0.displayName = 'Input LRS Route Feature'
        params0.parameterType = 'Required'
        params0.direction = 'Input'
        params0.datatype = 'GPFeatureLayer'
        params0.filter.list = ['POLYLINE']
        params0.displayOrder = 1

        params1 = arcpy.Parameter()
        params1.name = 'input_field_fromMeas'
        params1.displayName = 'From-Measure Field'
        params1.parameterType = 'Optional'
        params1.direction = 'Input'
        params1.datatype = 'Field'
        params1.parameterDependencies = [params0.name]
        params1.displayOrder = 4

        params2 = arcpy.Parameter()
        params2.name = 'input_field_toMeas'
        params2.displayName = 'To-Measure Field'
        params2.parameterType = 'Optional'
        params2.direction = 'Input'
        params2.datatype = 'Field'
        params2.parameterDependencies = [params0.name]
        params2.displayOrder = 5

        params3 = arcpy.Parameter()
        params3.name = 'output_sld_name'
        params3.displayName = 'Output GDB SLD Name'
        params3.parameterType = 'Required'
        params3.direction = 'Input'
        params3.datatype = 'GPString'
        params3.displayOrder = 6

        params4 = arcpy.Parameter()
        params4.name = 'input_bool_measSource'
        params4.displayName = 'Use measure values from data source'
        params4.parameterType = 'Required'
        params4.direction = 'Input'
        params4.datatype = 'Boolean'
        params4.value = False
        params4.displayOrder = 3

        params5 = arcpy.Parameter()
        params5.name = 'input_route_id'
        params5.displayName = 'Route Identifier Field'
        params5.parameterType = 'Required'
        params5.direction = 'Input'
        params5.datatype = 'Field'
        params5.parameterDependencies = [params0.name]
        params5.displayOrder = 2

        return [params0, params1, params2, params3, params4, params5]

    def isLicensed(self):
        """Set whether the tool is licensed to execute."""
        return True

    def updateParameters(self, parameters):
        """Modify the values and properties of parameters before internal validation is performed. This method is called whenever a parameter has been changed."""
        if bool(parameters[4].value):
            parameters[1].enabled = False
            parameters[2].enabled = False
        else:
            parameters[1].enabled = True
            parameters[2].enabled = True
        return

    def updateMessages(self, parameters):
        """Modify the messages created by internal validation for each tool parameter. This method is called after internal validation."""
        return

    def execute(self, parameters, messages):
        """The source code of the tool."""
        projectWS = arcpy.env.workspace
        input_routeLayer = parameters[0].valueAsText
        input_froMeas = parameters[1].valueAsText
        input_toMeas = parameters[2].valueAsText
        outputName = parameters[3].valueAsText
        input_bool_measS = parameters[4].value
        input_route_rid = parameters[5].valueAsText
        deleteList = []

        routeLayerPath = _getCatalogPath(input_routeLayer)
        routeLayerCopy