*  Immediately add a campaign to the search index so that it shows up in search, finder, and at /campaigns:  
      navigate to https://www.dosomething.org/admin/config/search/apachesolr and select "Index queued content (50)".

*  Fix broken image urls, node paths, etc:
   1.  Visit admin/config/search/apachesolr and "Queue all content for reindexing"
   2.  "Index Queued Content (50)" repeatedly until all items have been indexed.  "Index all queued content" has issues w/Varnish so it may not work as expected.
