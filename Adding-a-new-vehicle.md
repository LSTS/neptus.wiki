## Adding a new vehicle
In order to add a new vehicle to Neptus we need to add an XML file describing it. You can find them in `vehicles-defs` folder.

The format for naming these files is the following: _dd-\<vehicle_name\>.nvcl_ (for example _19-lauv-seacon-1.nvcl_).
_dd_ is a number usually for ordering. Usually to group together similar vehicles. The _<vehicle name>_ is the unique name (id) for the vehicle. Usually lower case with no spaces.

This vehicle configuration file has the following sections: _properties_, _feasibleManeuvers_, _communication-means_, and _consoles_ (which can be empty).
The _properties_ sets vehicle basic characteristics as the name, id, and appearance. The _feasibleManeuvers_ indicates the maneuvers that the vehicle is capable of executing as well as their default values. The _communication-means_ indicates the IMC ID and default IP and ports as well as transports active. The _consoles_ is just an indication of what console is to be used for the vehicle (more or less deprecated).

## Sample file
So let us look of a basic sample file with a vehicle supporting only GoTo. File _99-foo-1.nvcl_.

`

`

