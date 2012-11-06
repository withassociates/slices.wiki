You can use the generator to make new slices. The command takes the form:

```shell
rails g slice slice_name field_name:field_type
```

**Example:** A simple slice with one text field:

```shell
rails g slice simple text:text
```

**Example:** A complex slice with multiple fields:

```shell
rails g slice complex title:string images:attachments featured_at:date_time confirmed:boolean description:text
```

The available field types are:

* **string:** short text
* **text:** longer text
* **attachments:** images or other files
* **date:** date
* **date_time:** date and time
* **boolean:** yes/no values