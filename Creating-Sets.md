1. Create a set slice:

   ```shell
   rails g slice post_set
   ```

2. Create the placeholder slice (skip this step if it already exists):

   ```shell
   mkdir -p app/slices/placeholder/templates && \
   echo "require File.join Slices.gem_path, 'app', 'models', 'placeholder_slice'" > app/slices/placeholder/placeholder_slice.rb && \
   echo "<li><em>The content for each entry will be rendered here.</em></li>" > app/slices/placeholder/templates/placeholder.hbs
   ```

3. Restart the app server, and start creating entries.

4. Create a page in the CMS, convert it to a set page:

   ```shell
   rails runner "Page.find_by_path('/blog').update_attributes(:_type => SetPage)"
   ```

   **NOTE:** Replace `'/blog'` with the path of your set page.

5. Edit the index template, add your Post Set slice to the appropriate container.

6. Edit the entry template, add the Placeholder slice to the appropriate container(s). 

