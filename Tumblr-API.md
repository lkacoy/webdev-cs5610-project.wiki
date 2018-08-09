The third-party API that I chose to integrate with my project is the [Tumblr API](https://www.tumblr.com/docs/en/api/v2).

This API is using only some GET requests that required an API secret key. The primary use case for these requests is to get some blog information and the avatar of a blog. Please see direct links to the main API requests used.

* [/info](https://www.tumblr.com/docs/en/api/v2#blog-info)
* [/avatar](https://www.tumblr.com/docs/en/api/v2#blog-avatar)

These API requests can be executed using the following scenario:

* Go to the project home page [https://cs5610project-angular-lexi.herokuapp.com/](https://cs5610project-angular-lexi.herokuapp.com/)
* Underneath the headers, you will find a paragraph stating "Interested in finding some inspiration before creating your own?" Click the link following this sentence
* This leads to a search page. You can search for blogs on Tumblr here. From here you can click a link to leave the website and go to Tumblr.
* Click "View Blog Info" in the first table cell of any search result. This will display a new page detailing information about that blog. It will also retrieve the blog's avatar and display it in the top left corner. 