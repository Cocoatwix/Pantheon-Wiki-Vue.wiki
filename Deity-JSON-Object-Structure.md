Each deity on the wiki's database is stored as a JSON object. The collection of all JSON objects is then placed in an array. Each deity is specified with the following properties:

**id**: The unique ID for the deity as a string. IDs start at zero and count up sequentially.

**name**: The name (string) of the deity, typically specified as a first and last name separated by a space. This is displayed when pages are listed and at the top of each respective page.

**cover**: A link (string) to a cover image for the deity. This is displayed when pages are listed and at the top of each respective page. The optimal size for the cover image is 400px by 400px, though it can be any size.

**gallery** _(unused)_: This is an array which holds links (strings) to images of the deity in question. These are to be displayed at the bottom of the page.

**headers**: An array of strings, each corresponding to the paragraph headers on each deity's page, listed above their respective descriptions. The position of a header in this array determines which description the header is tied to (i.e. the first header will be placed above the first description paragraph, etc.). An empty string as the header is used to denote the lack of a header (i.e. simply adding space between subsequent paragraphs). The typical ordering for headers is: **General**, **Connection to VTC**, **Attributes**.

**descriptions**: An array of strings, each corresponding to a paragraph of information regarding the deity in question. Markup for these paragraphs is planned, but currently unimplemented.

**rating** _(unused)_: A string of a number representing the number of up-votes a page has received.

**dateModified**: A string of the most recent date that the page has been modified. This is automatically updated when a page is created or modified using the web app. Dates are specified as YEAR/MONTH/DAY.