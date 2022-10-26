Manual Test Plan:

# Authentication:
Refer to `Authorization Frontend` Manual Test<br>

# Homepage & New Listing
@test 1.1: homepage renders all listings that are currently active (status="LISTING") and are not created by the current user <br>
@test 1.2: `New Listing` page allows user to fill out a form for a new listing<br>
@test 1.3: Shows successful alert when new listing is successfully created<br>
@test 1.4: New listing shows inside `History` tab<br>
@test 1.5: Clicking on any listing from the homepage shows a detailed page about that listing<br>
@test 1.6: Clicking `I'm Interested` will subscribe the user to the listing and shows successful alert<br>
@test 1.7: The items the user are interested in will no longer show in homepage, but instead will show inside their history tab<br>
<br>
<img src="/uploads/bccbe7505acb267692b3f5ec3d613f16/image.png" alt="drawing" width="300"/>
<img src="/uploads/f758dc225f28c405b61dd192e797a855/image.png" alt="drawing" width="300"/>
<img src="/uploads/41649031b4c6fdc47a39860f66e17ae5/image.png" alt="drawing" width="300"/>
<img src="/uploads/d081824a4d1220253f80b4d676b741fb/image.png" alt="drawing" width="300"/>
<img src="/uploads/822b0bbf54ea825ef3d3537f957ac46a/image.png" alt="drawing" width="300"/>
<img src="/uploads/4dd8f44e1405f24888fbb1586d485ee1/image.png" alt="drawing" width="300"/>
<img src="/uploads/a4167435041c9dd626398ce241845fc3/image.png" alt="drawing" width="300"/>

# History & Listing Modification
@test 2.1: `History` tab contains all listings that belong to the user & all the listings that the user is interested in <br>
@test 2.2: Clicking on any card will show a manager view of that listing <br>
@test 2.3: User can edit their listing with the form element be filled with the current listing's appropriate values<br>
@test 2.4: User can mark the listing as `Complete`, followed by a successful alert, and updates its card inside `History` tab<br>
@test 2.5: User can mark the listing as `Canceled`, followed by a successful alert, and updates its card inside `History` tab<br>
<br>
<img src="/uploads/2b36b4ca8a8efa8be593ea9381f324f7/image.png" alt="drawing" width="300"/>
<img src="/uploads/fba1ae2a9e6ad08325d3d36cc29dff18/image.png" alt="drawing" width="300"/>
<img src="/uploads/79f8647d6a7a7beb46e9b057aefce9b3/image.png" alt="drawing" width="300"/>
<img src="/uploads/67280f5deb0d156d87062b7db3ff5434/image.png" alt="drawing" width="300"/>
<img src="/uploads/244f722306f9a1336f3dba83ef1637d4/image.png" alt="drawing" width="300"/>
<img src="/uploads/de0bbc974052c019608a7364b68cf9e1/image.png" alt="drawing" width="300"/>
<img src="/uploads/d57ecbd07f20bd85d8e6c17b04481490/image.png" alt="drawing" width="300"/>

# Profile
@test 3.1: `Profile` page shows the current user's `name`<br>
@test 3.2: Clicking `Log Out` will log user out of their session<br>
<br>
<img src="/uploads/e326dd5e6c35aa7319dd6cb50a16e574/image.png" alt="drawing" width="300"/>
<img src="/uploads/930a10b8a33591787fe054914241706b/image.png" alt="drawing" width="300"/>