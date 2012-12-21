#### Enabling Snippets

To enable Snippets, add the following to `config/initializers/slices.rb`

    Slices::Config.use_snippets!

#### Creating a new snippet

Enter into the rails console and create a new snippet:

    $ Snippet.create( :key => 'en.my_snippet' )

#### Using a snippet in a layout

    <%= t('my_snippet') %>

or `if_t` will render nothing if the snippet doesn't exist

    <%= if_t('my_snippet') %>