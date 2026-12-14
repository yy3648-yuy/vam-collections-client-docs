V&A Collections Client
======================

Explore the Victoria and Albert Museum collection from Python. Search results
are pandas DataFrames; individual object details are dictionaries. Use system
numbers to connect the two. Objects with the same title can have different
system numbers.

Getting started
---------------

From the ``Final_Project`` directory, install the local package and run the
example. Python 3.13 or later and uv are required. No API key is needed.

.. code-block:: bash

   uv sync
   uv run python examples/search_silk.py

Search and inspect an object
----------------------------

.. code-block:: python

   from vam_client.client import get_object, search_objects

   matches = search_objects("jewellery", page_size=3, images_only=True)
   if not matches.empty:
       item = get_object(matches.iloc[0]["system_number"])
       print(item["object_type"], item["image_ids"])

Use ``search_all()`` when you want a specific number of distinct objects.
Use ``get_cluster_counts()`` when you want the museum's counts for a keyword
rather than counts computed from your sample.

Worked example
--------------

Open ``notebooks/va_collections_vignette.ipynb`` to compare searches for
dress, silk, and jewellery. The notebook distinguishes small search samples
from API-reported material counts. Live results may change over time.

Request behavior
----------------

The client spaces request starts at least one second apart within a single
Python process. A connection failure, timeout, or selected temporary server
error may trigger one retry. A rate-limit response stops the request. The
client does not track a daily quota across processes.

Sources and reuse
-----------------

See the `V&A Collections API guide <https://developers.vam.ac.uk/guide/v2/>`_
for the original data source. The project license applies to the client code;
museum records and images remain subject to the museum's terms.

.. toctree::
   :maxdepth: 1

   api
