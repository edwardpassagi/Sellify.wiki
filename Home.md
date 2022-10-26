# Sellify Full Tests

## Authentication:
Refer to `Authorization Frontend` Manual Test<br>

## Homepage & New Listing
@test 1.1: homepage renders all listings that are currently active (status="LISTING") and are not created by the current user <br>
@test 1.2: `New Listing` page allows user to fill out a form for a new listing<br>
@test 1.3: Shows successful alert when new listing is successfully created<br>
@test 1.4: New listing shows inside `History` tab<br>
@test 1.5: Clicking on any listing from the homepage shows a detailed page about that listing<br>
@test 1.6: Clicking `I'm Interested` will subscribe the user to the listing and shows successful alert<br>
@test 1.7: The items the user are interested in will no longer show in homepage, but instead will show inside their history tab<br>
<br>
<img src="https://user-images.githubusercontent.com/36777571/197905711-0250cac6-f827-410b-947f-24f74d929cd4.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906210-38694a8a-de9d-4090-a9c5-f65b9d18e38a.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197905840-306fbf87-c6ba-439d-b4f4-1434d8a7ccc8.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197905848-350fa24c-e529-48cb-aa7a-63ba9b801fa1.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197905855-067d5bd3-7529-49bc-9e59-f448282aa342.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197905867-14eb3f12-7edc-4436-85a8-52f7d1857a1a.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197905878-f4a9c616-b5a2-4670-a3ab-885971a6a473.png" alt="drawing" width="300"/>

## History & Listing Modification
@test 2.1: `History` tab contains all listings that belong to the user & all the listings that the user is interested in <br>
@test 2.2: Clicking on any card will show a manager view of that listing <br>
@test 2.3: User can edit their listing with the form element be filled with the current listing's appropriate values<br>
@test 2.4: User can mark the listing as `Complete`, followed by a successful alert, and updates its card inside `History` tab<br>
@test 2.5: User can mark the listing as `Canceled`, followed by a successful alert, and updates its card inside `History` tab<br>
<br>
<img src="https://user-images.githubusercontent.com/36777571/197906383-e818b5ce-b91a-4fb5-9cbd-80ee969aa07d.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906388-b791c98b-5b23-4974-9f77-85ad5e5cb3b5.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906402-3a9389d4-400f-4161-bb10-c5fdc916a870.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906425-6e537fe1-3ec1-4c51-aea5-d86fc9f86c73.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906433-97cd1b9d-e74b-4d81-b71b-e6f5a5128f46.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906438-2e836832-2081-4311-a738-da485b9c6218.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906447-2e134a90-b42b-4833-957d-8d47857ff9b6.png" alt="drawing" width="300"/>

## Profile
@test 3.1: `Profile` page shows the current user's `name`<br>
@test 3.2: Clicking `Log Out` will log user out of their session<br>
<br>
<img src="https://user-images.githubusercontent.com/36777571/197906740-b2251cdf-407d-4379-87da-8c440a72d75f.png" alt="drawing" width="300"/>
<img src="https://user-images.githubusercontent.com/36777571/197906754-c6ef0f42-292e-4d91-99c1-838087565afb.png" alt="drawing" width="300"/>