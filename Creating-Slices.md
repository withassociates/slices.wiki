#### A basic slice

The quickest way to create a slice is to use the generator. In this example
we're going to create a slice called 'title_body' with a title and body fields.

    $ rails generate slice title_body title:string body:text

The syntax is field_name:field_type.

#### Slice Field Types

    Field Type   | Best for               | HTML Control
    string       | Single lines of text   | Text input
    text         | Multiple lines of text | Textarea
    boolean      | Settings               | Checkbox input
    date         | Dates                  | Date input
    datetime     | Times                  | Datetime input
    attachments  | Files and images       | Attachment composer

An example of a complicated slice:

    $ rails g slice carousel title:string gallery:attachments link:page
