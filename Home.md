# Welcome to the sinope-1 wiki!

Sinope-1 contain two custom components:
- Neviweb, allow to manage your Sinopetech devices via there web portal.
- Sinope, allow to manage your Sinopetech devices directly via your GT125 router.

## Changelog:

# 1.0.0

- Add support for Custom_updater
Install the custom_component Custom updater in your HA setup. Add this to your configuration.yaml to be able to track Neviweb and Sinope custom components.
``custom_updater:``
   ``track:``
     ``- components``
   ``component_urls:``
     ``- https://github.com/claudegel/sinope-1/tree/master/custom_components.json``

Then restart HA. 