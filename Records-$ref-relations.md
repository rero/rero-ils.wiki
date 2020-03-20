**libraries**

1. organisation *(required)*

**locations**

1. library *(required)*

**items**

1. organisations
1. locations *(required)*
1. documents *(required)*
1. holdings
1. item\_types *(required)*

**loans**

1. items
1. organisations

**vendors**

1. organisations *(required)*

**circ\_policies**

1. organisations *(required)*
1. libraries
1. patron\_types
1. item\_types

**patrons**

1. patron\_types *(required for role: patron)*
1. libraries *(required for role: librarian and system_librarian)*

**holdings**

1. item\_types
1. locations
1. documents

**patron\_transaction\_events**

1. patron\_transactions
1. libraries *(required)*
1. patrons

**acq\_accounts**

1. budgets *(required)*
1. libraries *(required)*
1. organisations

**acq\_orders**

1. vendors *(required)*
1. libraries *(required)*
1. organisations

**budgets**

1. organisations

**patron\_transactions**

1. patrons *(required)*
1. notifications
1. organisations

**notifications**

1. loans *(required)*

**acq\_order\_lines**

1. acq\_accounts *(required)*
1. acq\_orders
1. documents *(required)*
1. organisations
