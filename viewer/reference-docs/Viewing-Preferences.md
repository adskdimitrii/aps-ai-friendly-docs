# Preferences

Source: https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/Preferences/

---

Autodesk.Viewing

# Preferences

Application preferences.

Use [Viewer3D#getPreferences](Viewing-Viewer3D.md#getPreferences/) to access the viewer’s preferences instance.

# Methods

## [get(name)](#get-name)

Get named preference value.

### Parameters

- name*string Preference name, e.g. one of [Prefs](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#Prefs/), [Prefs2D](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#Prefs2D/) or [Prefs3D](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#Prefs3D/).

* Required

### Returns

| type | description |
| --- | --- |
| boolean, number, string, null, undefined | Preference value, or `undefined` if the preference does not exist. |

## [set(name, value, notify)](#set-name-value-notify)

Set named preference value.

### Parameters

| name*   string | Preference name, e.g. one of [Prefs](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#Prefs/), [Prefs2D](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#Prefs2D/) or [Prefs3D](https://aps.autodesk.com/en/docs/viewer/v7/reference/Viewing/#Prefs3D/). |
| --- | --- |
| value*   boolean, number, string, null | Preference value. |
| notify   boolean | If true then `Autodesk.Viewing.PREF_CHANGED_EVENT` is fired and the listeners added via [Preferences#addListeners](Viewing-Preferences.md#addListeners/) are called. |

* Required

### Returns

| type | description |
| --- | --- |
| boolean | True if the value changed, false otherwise. |

## [addListeners(name, onChangedCallback, onResetCallback)](#addlisteners-name-onchangedcallback-onresetcallback)

Listen for preference changed and reset events. The callbacks receive the new preference value as their only argument.

### Parameters

| name*   string | Preference name. |
| --- | --- |
| onChangedCallback*   function | Function called when the preference is changed. |
| onResetCallback   function | Function called when the preference is reset. Defaults to `onChangedCallback`. |

* Required

## [removeListeners(name, onChangedCallback, onResetCallback)](#removelisteners-name-onchangedcallback-onresetcallback)

Remove listeners for preference changed and reset events. Pass the same callbacks that were passed to [Preferences#addListeners](Viewing-Preferences.md#addListeners/).

### Parameters

| name*   string | Preference name. |
| --- | --- |
| onChangedCallback*   function | Function called when the preference is changed. |
| onResetCallback   function | Function called when the preference is reset. Defaults to `onChangedCallback`. |

* Required
