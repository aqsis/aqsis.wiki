| Proposal ||
---- | ----
Title: | Auto render pass primitive visibility control
Proposer: | Paul Gregory
Date: | 2006/02/16
Status: | Under discussion
History: | 2006/02/16 - Change proposal to adopt “grouping” “membership” attribute/property used by other renderers.

# Requirement

With the introduction of autoshadows, and the promise of other automatic rendering passes, Aqsis' users need a way of controlling the visibility of primitives within those passes. For example, it is common in shadow passes to exclude any primitives that cannot cast a shadow on anything else, such as floor planes. Under normal circumstances, this is achieved by not including the primitives in the **`RiFrame`** for that shadow pass, however, in the context of auto\* passes, that is not an option, as there is only one frame, and the world is specified only once.

We need a way of assigning fine visibility control to primitives within the scene so that they can be switched on and off depending on the pass being rendered.

# Proposal Implementation Details

The proposal is to provide a mechanism to assign **“grouping”** to primitives in the scene, then determine in the attribute that initiates an extra pass the **“subset”** of those groups to consider during rendering. This proposal has the advantage that it uses common functionality offered by other renderers, and therefore likely to be offered by tool integrations. In addition, the grouping mechanism applies equally well to raytracing when it becomes available, with the `trace()` [RSL](RSL) function allowing specification of a **“subset”** option.

1. A **“grouping”** attribute can optionally be applied to primitives with a **“string membership”** property to control the groups that the primitive(s) are a member of. The **“membership”** property is a string that contains a list of group names, separated by either a space or a **,**. The list can optionally be prepended by a **+** or a **-** to indicate that the group names in the list should be added to or removed from any existing group names.

    ```
    Attribute "grouping" "string membership" ["shadowpass1"]
    ...
    Attribute "grouping" "string membership" ["+shadowpass2,shadowpass3"]
    ...
    Attribute "grouping" "string membership" ["-shadowpass2"]
    ```

2. The **“autoshadows”** (the only current auto\* pass available) attribute can optionally include a property, **“subset”** that defines the group names that should be included in the shadow pass.

    ```
    Attribute "autoshadows" "string shadowmapname" ["shadow1.map"] "string subset" ["shadowpass1"]
    Attribute "autoshadows" "string shadowmapname" ["shadow2.map"] "string subset" ["shadowpass1,shadowpass3"]
    ```

***

# Comments

| name 	| date |
---- | ----
| comment ||
