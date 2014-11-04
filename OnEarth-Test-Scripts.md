# OnEarth Test Scripts

## test_mrfgen.py - tests for mrfgen

Requires test/ directory that contains the test configurations and a test image for comparison.  Tiled test imagery for polar is downloaded from the web.

To run:
```
cd src/mrfgen
./test_mrfgen.py
```

The script will generate three MRF files:

    A global paletted PNG in Geographic projection
    A tiled RGBA JPEG in Polar Stereographic North projection
    A Blue Marble PNG in Web Mercator projection

The following items are tested:

    PNG MRF can be produced
    JPEG MRF can be produced
    MRF can be created from single global image
    MRF can be created from tiled images
    MRF uses valid MRF driver
    MRF contains triplet files
    MRF is in the correct projection
    MRF is correct size
    MRF uses correct pixel size
    MRF uses correct geographic origin
    MRF contains correct number of overviews
    Paletted PNG MRF contains 256 colors
    Paletted PNG MRF matches expected colors
    Paletted PNG MRF can be converted correctly to PNG
    Paletted PNG MRF matches expected output file
    RGBA JPEG MRF can be converted correctly to JPEG
    RGBA JPEG MRF matches expected size
    Transparent PNG empty tile can be used
    Black JPEG empty tile can be used
    Imagery can be reprojected to Web Mercator projection

The following are not yet included in tests:

    Granule tiles (resizing)
    Color map manipulations

## test_configure_layer.py - tests for oe_configure_layer and related tools

Requires test/ directory that contains the test configuration.

To run:
```
cd src/layer_config/test
./test_configure_layer.py
```
The script will configure a layer (MODIS_Aqua_Aerosol) and generate the GetCapabilities, GetTileService, and cache configurations for WMTS and TWMS.

The following items are tested:

    WMTS cache configuration is generated
    WMTS GetCapabilities is generated
    WMTS staging files are created
    TWMS cache configuration is generated
    TWMS GetCapabilities is generated
    TWMS GetTileService is generated
    TWMS staging files are created
    Layer is found in GetCapabilities files
    Layer is found in GetTileService file
    Layer is found in cache configuration files
    Cache configuration contains correct pattern for layer
    Cache configuration contains correct archive location for layer
    No errors are reported in oe_configure_layer
    Vertical SVG color map legend is generated
    Horizontal SVG color map legend is generated
    "DETECT" time is used to detect time period

The following are not yet included in tests:

    Time detection verification
    Multi-day period detection
    Sub-daily time period detection
    All command line options

## oe_generate_legend.py samples

Sample color maps for legend generation can be found in src/oe_generate/legend/samples

Generate classification type legend:
    oe_generate_legend.py -c sample_classifications.xml -o sample_classifications.svg
Generate vertical legend with discrete values as svg with tooltips:
    oe_generate_legend.py -c sample_discrete.xml -f svg -r vertical -o sample_discrete.svg
Generate horizontal legend with continuous range as png:
    oe_generate_legend.py -c sample_MODIS.xml -f png -r horizontal -o sample_MODIS.png
Generate classifications with vertical data values:
    oe_generate_legend.py -c sample_range_class.xml -r vertical -o sample_range_class.svg