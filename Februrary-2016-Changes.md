#February 2016 Update

I think things are at a point where it makes sense to deploy this huge patch and start collecting new bugs. A lot of underlying systems have been improved,and some frontend stuff has gotten a lot better as well.

The overarching goal of the work in this branch is to make the ElvisDatabase an easier project to develop and support in the future. To this end, most of the changes involved collecting the threads of various implementations into single classes and standardizing their behavior. In some cases, features were entirely re-written, as it didn't make sense to update a cruddy implementations for these new APIs.

#Improvements

* **Standardized Serializers.** All serializers have been re-written and made interdependent. In the past, each object serializer would define additional serializers for the nested objects it needed to serialize. This was redundant and difficult to maintain. This has been completely removed, and the entire site now runs on a single set of serializers which depend on common atomic (or minimal) serializers for their nested objects, e.g., if a Composer and Collection both contain a Piece, then both the `ComposerSerializer` and `CollectionSerializer` will use the same `PieceMinSerializer` to serialize the piece.

* **Caching all Serialization Results.** Thanks to the standardization, it is possible to cache the results of serialization in a large LRU redis cache. This speeds up the site tremendously, as a redis cache hit is some 10x faster than retrieving and serializing the object from the DB. Also, since the serializers are hierarchical, the `FullPieceSerializer` can check the cache for the serialization results of its composer, movements, and attachments, etc. Since so many objects on the site are essentially collections of other objects, this offers enormous speedup.

* **Standardized Views.** Nearly all views have been standardized by subclassing the new ElvisDetailView and ElvisListCreateView classes in views/common.py. The obvious advantage of this is that it is now much easier to apply common view behavior and privacy policies. Some have already been implemented, including:

    * **Object permissions.** On detail views, the permissions of the `request.user` in regards to the requested object will be checked and synthesized into can_edit and can_view keys (Django does not have a default implementation for object-level permissions).
    * **Default HTTP verb behavior.** HTTP verb usage has been improved site-wide, and the default permission checks are implemented in these views. PATCH and DELETE are now used for their intended behavior (instead of hiding everything in POST requests).
    * **List filtering and sorting.** Some keys have already been implemented for filtering and sorting the list view query-sets. In the future, list templates can implement buttons to make these features obvious.

* **Standardized Common Templates.** Most pages on the site have had their templates standardized. A number of new base templates have been created, as well as some new snippets that can be imported. For instance, all detail pages now extend a base_detail.html template. This will make it much easier to update and improve all detail/list templates at once in the future.

* **Reworked Download Cart Backend.** The user's cart is now stored in cached session data, rather than as a table in the DB. This makes adding, removing and checking items in the cart way faster, as the cart is simply a cached dict of UUIDs. The cart is dumped to the database at logout time, and read into the session at log in time.

* **Other General Download Improvements.**
    * **No more file selector page.** The page where the objects in the cart where deconstructed into a table of attachments, with check-boxes to select files, has been removed. In it's place is simply a modal which pops up when the user clicks 'download'. This modal has a dropdown multiselect list with available extension types and counts in the user's cart.
    * **No more download-progress bar page.** The progress bar is included in the modal mentioned above. All download activity happens on the cart page now.
    * **Directories in zip files.** All files produced for user download now have hierarchical directories rooted at composers, and have included metadata for each object. This makes it much easier to figure out which file is associated with which object.

* **Cart Button Improvements.** Cart buttons now receive `in_cart` data from the backend, and can use JS to request updates for this status. The result is that cart buttons draw instantly on all pages, and can also be updated on an otherwise static page. The script for requesting a refresh of cart buttons has been updated and made more efficient.

* **Site-wide UUID Consistency.** Most models have been given unique UUIDs, and these UUIDs are reflected in Solr (rather than creating a UUID each time the document was updated). This makes it much easier to refer to specific objects, and ensure no duplication in the solr index. Previously, the only id's were integers starting from 0. These had to be combined with model type in order to actually refer to the model, as there was a 0th Piece, 0th Movement, etc... These id's are still present, but the UUIDs are now used for the cart, cache, and solr index - simplifying all 3 hugely.

* **File serve improvements.** Files are now served by a permission protected view, rather than the django static viewer (which was only meant for development).

* **All python dependencies updated.** In particular:
    - Django 1.8.1 -> Django 1.9.1
    - Rest Framework 3.1.1 -> Rest Framework 3.3.2
