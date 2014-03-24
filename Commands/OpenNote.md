# The Open Note Command

The command to open a note is

    open_evernote_note

it accepts the following parameters:

Param           | Description
----------------|------------------------------------------
`note_guid`     | The unique id of a note to be opened
`from_notebook` | A notebook's title
`with_tags`     | A list of tags
`by_searching ` | Either `true` (will prompt for query) or a string representing a search query
`order`         | One of `created`, `updated`, `relevance` or `title`
`ascending`     | If `true` order in ascending order
`convert`       | If `true` convert the contents to Markdown (default is true)

# Usage

The `open_evernote_note` command's parameters control how the note to be opened is selected.

If `note_guid` is specified, the other parameters are ignored and the note with the specified guid is opened, if found.
This can be helpful in defining a key-binding that opens a favourite note.

If `note_guid` is not specified then a palette with a list of notes will be shown so the user can select the one to be opened. The notes in the palette are filtered according to the other parameters as follows.

If `from_notebook` and/or `with_tags` are specified, the notes in the palette will be filtered by notebook and tags.
If `by_searching` is `true` then a prompt will ask for a query and the palette will show the results of the search. If `by_searching` is a string, it will be used as the query without prompting. The `from_notebook` and `with_tags` parameters will also be used to filter the results if set. This can be useful to define key-bindings to saved searches.

The `order` and `ascending` control the order of the notes displayed in the palette.

The `max_notes` setting controls the maximum number of notes that can be displayed in the palette.
The `notes_order` and `notes_order_ascending` settings set the default ordering.
These settings can be changed in `Evernote.sublime-settings`.
