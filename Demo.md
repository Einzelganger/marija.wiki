## Demo

There is an online demo available at [http://demo.marija.io/](http://demo.marija.io/) that contains data of several sources. These are three examples.

### Enron (Elasticsearch)

Enable the data source **enron** by clicking on the eye icon in the configuration window. Next click on the refresh icon to retrieve the fields. Now fields can be added and a search for keywords can be done in the search bar on top.
Example fields:

- to 
- recipients
- bcc
- cc
- sender

### Twitter

Enable the data source twitter by clicking on the eye icon in the configuration window. Next click on the refresh icon to retrieve the fields. After adding fields to the search scope, it is possible to search for keywords and see the relations between tweets. 
Example fields:

- in_reply_to_screen_name
- user.screen_name
- user.name
- mentions
- tags

### Blockchain
 
Enable the data source blockchain to search Bitcoin addresses, then click on refresh to retrieve the fields. After enabling the fields, a search for Bitcoin addresses (for example 17TaZ6qkf7ot9nkFLZPV9kjbWByPfjm9c4, 1ABwEbyQ67U2PqbWJCyhL4LZYF3agxVGDe) can be conducted to see how transactions relate. 
Example fields:

- input_tag
- output
- relayed_by

### FreedomHosting (Elasticsearch)

Enable the data source freedomhosting2 by clicking on the eye icon in the configuration window, then click the refresh button to retrieve the fields. Now that the fields are retrieved, a search can be conducted.
Since this datasource has so many fields, here is an example query to search for users on multiple hidden Wordpress sites. First enable the fields:

- wp_users.user_email 
- wp_users.display_name 
- phpbb_users.user_email
- mybb_users.email

Now the data in these fields can be examined by entering the query"_exists_:wp_users.user_email" in the search box.


