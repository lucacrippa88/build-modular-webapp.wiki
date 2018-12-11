Function generateList() creates a list of posts with pagination by considering as input:

* The category to be shown (max 1)
* True/False flag if want to show archived or a not archived posts within the selected category
* The max number of posts to show: leave empty ("") to show all posts 
* The dynamically selected page number
* The page name in which the function is used (e.g. index.php)
* The type of pagination: "onlypage" to get from URL parameters only page number, "onlycategory" to get only the category, "all" to get both page number and category
* The max number of posts to be shown in a page

Inside generateList() are called other two functions:

* generatePagination()
* pageClick()