# Contributing to the CEC Dongle Research Project (DRAFT)

> [!INFO]
> This is an initial draft and subject to change in the future.

Thank you for helping with expanding the dataset of USB-C dongles/docks for CEC support.

Results fall into three (3) main categories, each category is also split into `working` and
 `non-working`.

1: USB-C to HDMI (dongles/cables/adapters)

This category includes simple/small dongles that adapt USB-C into one (1) or more
 ports, including but not limited to HDMI, which are not intended for "stationary"
 setups.

2: USB-C Docks

This category includes everything that adapts USB-C into various other ports,
often including a display output (HDMI/DP), USB-A/C ports and a network jack.
Basically everything intended for more permanent setups where you don't keep
moving the dock around.

This distinction is more or less arbitrary though and of less importance,
 as the line between the two can get blurry at times.
This makes looking for one or the other real fun on sites like amazon as
 most sellers label their dongles as docks, rendering the search borderline
 useless :).

3: DisplayPort to HDMI Adapters

This one is quite self-explanatory.
Adapt your GPU's DisplayPort output to HDMI with the added bonus of being
 able to wake your telly from standby or switch inputs without having to
 fiddle about with a remote.

## Submitting test results

> [!INFO]
> Level of information detail
> 
> Please be as accurate/specific as you can for stuff like HDMI/DP/USB versions and transfer rates.
> If you can't find any information in regards those, you can just say `HDMI`, `DisplayPort`, `USB-A/C` and so on.
>
> Information on the used ICs is appreciated but not mandatory (as is evident by the current dataset).
>
> The `Notes` field is for any relevant information that doesn't fit in the other columns.
> Say for example, CEC works in a limited fashion, like audio not working or stability issues.

### Pull Requests

It is recommended to open a pull request to add your results.
While it is preferred to only do one (1) commit per device, there will be
 no "punishment" for adding a bunch of results in a single commit.

It's best to follow the existing schema and to just copy-paste the empty entry
 at the bottom of the category and status you want to add in the `README.md`.
For the picture you can take a product photo from the manufacturer or
 reseller sites. Try to only use images which show the device itself without
 added fluff. Fluff meaning stuff like text, feature advertisements, included 
 cables/stickers/whatnot.
But you don't have to edit the image if you can't fine
 one without the fluff.

File names must follow the schema of `<manufacturer>_<model>.jpeg|png`.
Image formats other than JPEG and PNG are fine too.
If there is no model to be found anywhere (like with the TUTOU 3in1 dongle),
you can just make up something descriptive that isn't overly long.

### Issues

If you aren't sure what data to include or to what "level of detail", or if you
 want to talk about it first, or if you need help, you can also open an issue.

