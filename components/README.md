# Components

One directory per shared engine or third-party component, then one per released build:

    components/<component>/<upstream-version>-r<revision>/
        SOURCE.md     upstream project, licence, changes, release download URL, SHA-256
        LICENSE       the component's own licence text
        NOTICE        required notices, where the licence or upstream project has them

Source archives are attached to releases, not committed to this tree. Applications that ship the identical build share one directory and one release.

| Component | Version | Licence | Source |
| --- | --- | --- | --- |

No components have been published yet.
