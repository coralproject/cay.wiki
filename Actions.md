
# Actions

## Auth

### Actions

- `LOGIN_INIT`
- `LOGIN_SUCCESS`
- `LOGIN_FAILURE`
- `LOG_OUT`

### Action creators

#### login

Attempts to login the user with the given credentials

params:

- email {string}
- password {string}

#### logout

Logout the current user

params: (none) 


## Comments

### Actions

- `COMMENTS_REQUEST`
- `COMMENTS_SUCCESS`
- `COMMENTS_FAILURE`
- `COMMENTS_EMPTY`

### Action creators

#### fetchCommentsByUser

Fetch user comments from xenia

params:

- userId {string}


## Filters

### Actions

- `FILTERS_CONFIG_LOADED`
- `FETCH_SECTIONS_REQUEST`
- `FETCH_SECTIONS_SUCCESS`
- `FETCH_SECTIONS_FAILURE`
- `FETCH_AUTHORS_REQUEST`
- `FETCH_AUTHORS_SUCCESS`
- `FETCH_DISTRIBUTIONS_REQUEST`
- `FETCH_DISTRIBUTIONS_SUCCESS`
- `FETCH_DISTRIBUTIONS_FAILURE`
- `FILTER_CHANGED`
- `SET_BREAKDOWN`
- `SET_BREAKDOWN_EDIT`
- `SET_SPECIFIC_BREAKDOWN`
- `SET_SPECIFIC_BREAKDOWN_EDIT`
- `RESET_FILTER`
- `RESET_FILTERS`
- `CLEAR_EDITABLE_FILTERS`
- `SORT`
- `FETCH_FILTER_RANGES_REQUEST`
- `FETCH_FILTER_RANGES_SUCCESS`
- `FETCH_FILTER_RANGES_FAILURE`

### Aciton creators

#### clearEditableFilters

Clear the applied filters and reinitialize them

params: (none)

#### fetchSections

Fetch the sections (sports, politics, etc) from the API

params: none

#### fetchSections

Fetch the asset authors from the API

params: none

#### setBreakdown

Update the current breakdown (author, section, all)

params:

- editMode {bool}

#### setSpecificBreakdown

Update the current specific breakdown (politics, a specific author or whatever)

params:

- editMode {bool}

#### filterChanged

Updates a filter

params:

- fieldName {string}
- data {any}

#### populateDistributionStore

Fetch filter distributions from xenia

params: none

#### resetFilters

Reset all filters

params: none

#### resetFilter

Reset a specific filter

params:

- name {string}

#### sortBy

Sort items by a specific criteria and direction

params:

- template {string}
- direction {number}

#### getFilterRanges

Fetch ranges for filters

params: none

## Flash Messages

### Actions

- `SHOW_FLASH_MESSAGE`
- `HIDE_FLASH_MESSAGE`

### Action creators

#### showFlashMessage

Shows a flash message

params:

- message {string}
- messageType {string}

#### hideFlashMessage

Hides the current flash message if there is one showing up

params: (none)


## Forms

### Actions

- `FETCH_SUBMISSIONS_REQUEST`
- `FETCH_SUBMISSIONS_SUCCESS`
- `FETCH_SUBMISSIONS_FAILED`
- `SET_ACTIVE_SUBMISSION`
- `UPDATE_ACTIVE_SUBMISSION`
- `UPDATE_WIDGET`
- `MOVE_WIDGET`
- `FETCH_FORM_REQUEST`
- `FETCH_FORM_SUCCESS`
- `FETCH_FORM_FAILURE`
- `APPEND_FORM_WIDGET`
- `DELETE_FORM_WIDGET`
- `DUPLICATE_FORM_WIDGET`
- `CREATE_INIT_FORM`
- `FORM_CREATED`
- `FORM_CREATION_FAILURE`
- `UPDATE_FORM`
- `FETCH_FORMS_REQUEST`
- `FETCH_FORMS_SUCCESS`
- `FETCH_FORMS_FAILURE`
- `REQUEST_EDIT_FORM_ACCESS`
- `EDIT_FORM_ACCEPTED`
- `EDIT_FORM_DENIED`
- `EDIT_FORM_LEAVE`
- `FETCH_FORM_GALLERY_REQUEST`
- `FETCH_FORM_GALLERY_SUCCESS`
- `FETCH_FORM_GALLERY_FAILURE`
- `FORM_STATUS_UPDATED`
- `FORM_STATUS_UPDATE_ERROR`
- `FORM_ANSWER_SENT_TO_GALLERY`
- `FORM_ANSWER_REMOVED_FROM_GALLERY`
- `FORM_ANSWER_REINSERT`
- `FORM_DELETED`
- `CREATE_EMPTY_FORM`
- `REPLACE_FORM_WIDGETS`
- `EDIT_ANSWER_BEGIN`
- `EDIT_ANSWER_UPDATE`
- `EDIT_ANSWER_CANCEL`
- `EDIT_ANSWER_REQUEST`
- `EDIT_ANSWER_SUCCESS`
- `EDIT_ANSWER_FAILED`
- `EDIT_FORM_REQUEST`
- `EDIT_FORM_SUCCESS`
- `EDIT_FORM_FAILURE`
- `UPDATE_FORM_INACTIVE_MESSAGE_REQUEST`
- `UPDATE_FORM_INACTIVE_MESSAGE_SUCCESS`
- `UPDATE_FORM_INACTIVE_MESSAGE_FAILURE`
- `PUBLISH_GALLERY_REQUEST`
- `PUBLISH_GALLERY_SUCCESS`
- `PUBLISH_GALLERY_FAILURE`
- `UPDATE_GALLERY_TITLE`
- `UPDATE_GALLERY_DESCRIPTION`
- `UPDATE_READER_INFO_PLACEMENT`
- `UPDATE_GALLERY_ORIENTATION`
- `UPDATE_FILTER_BY`
- `UPDATE_ORDER`
- `UPDATE_SEARCH`
- `CLEAN_SUBMISSION_FILTERS`
- `GALLERY_ENABLE_IDENTIFIABLE`
- `UPDATE_EDITABLE_PII`
- `RESET_EDITABLE_TEXT`

### Action creators

#### fetchForms

Fetch all forms from the server

params: (none)

#### fetchForm

Fetch a specific form

params:

- id {string}

#### deleteForm

Delete a form on the server

params:

- name {string}
- description {string}
- id {string}

#### requestEditAccess

Request permission for editing a form. Useful for blocking more than one editor

params:

- formId {string}

#### leavingEdit

User finished editing a form. Useful for blocking more than one editor

params:

- formId {string}

#### createEmpty

Creates an empty form form starting adding questions

params: (none)

#### replaceWidgets

Replaces actual form widgets

params:

- fields {array}

#### appendWidget

Append a widget to the current form

params:

- type {string}
- position {number}

#### duplicateWidget

Duplicate an existing widget and add it to the form

params:

- position {number}

#### deleteWidget

Remove a widget from the form

params:

- position {number}

#### updateWidget

Update a widget from the current form

params:

- id {number}
- data {object}

#### updateForm

Update current form data

params:

- data {object}

#### setActiveSubmission

Identifies the new current submission

params:

- submissionId {string}

#### updateActiveSubmission

Update current submission data

params:

- props {object}

#### saveForm

Saves a new form into the Backend

params:

- form {object}
- widgets {array}

#### editForm

Edits a new form into the backend

- form {object}

#### updateInactiveMessage

Updates the inactive message for closed forms

params:

- message {string}
- form {object}

#### fetchSubmissions

Fetch form submissions

params:

- formId {string}
- page {number}

#### updateSubmissionFlags

Update submission flags (bookmarked, flagged, etc)

params:

- props {object}

#### fetchGallery

Fetch a form answers gallery

params:

- formId {string}

#### sendToGallery

Sends an answer to the form gallery

params:

- galleryId {string}
- subId {string}
- answerId {string}

#### removeFromGallery

Removes an answer from the form gallery

params:

- galleryId {string}
- subId {string}
- answerId {string}

#### updateFormStatus

Update the form status (open, close)

params:

- formId {string}
- status {string}

#### beginEdit

Open the edit answer modal

params:

- galleryId {string}
- subId {string}
- answerId {string}

#### updateEditableAnswer

User types and changes an answer

params:

- text {string}

#### updateEditablePii

User updates a personal question

params:

- reply {string}
- idAnswer {string}
- value {string}

#### editAnswer

Post answer updates to the Backend

params:

- edited {bool}
- submissionId {string}
- answerId {string}
- formId {string}

#### updateGalleryTitle

Updates the current gallery title

params:

- title {string}

#### updateGalleryDesc

Updates the current gallery description

params:

- description {string}

#### updateReaderInfoPlacement

Updates the placement for the personal reader info (above, below)

params:

- placement {string}

#### updateGalleryOrientation

Updates the orientation for the gallery (horizontal, vertical)

params:

- orientation {string}

#### toggleIdentifiable

Show/Hide a personal identifiable answer from the gallery

params:

- id {string}
- add {bool}

#### publishGallery

Publish the current gallery and creates the html/js files

params: (none)

#### updateFilterBy

Updates the filter by parameter for searching form submissions (bookmarked, flagged, etc)

params:

- filterBy {string}

#### updateOrder

Updated the order for searching form submissions (asc, desc)

params:

- order {string}

#### updateSearch

Update the submission list search query

params:

- search {string}

#### cleanSubmissionFilters

Reset the submission filters

params: (none)

#### reinsertGalleryAnswer

Reposition a gallery submission

params:

- galleryId {string}
- key {number}
- position {number}

## Searches

### Actions

- `QUERYSET_SELECTED`
- `QUERYSET_REQUEST`
- `QUERYSETS_REQUEST`
- `QUERYSETS_REQUEST_FAILURE`
- `QUERYSET_REQUEST_FAILURE`
- `QUERYSETS_RECEIVED`
- `QUERYSET_RECEIVED`
- `QUERYSET_SAVE_SUCCESS`
- `QUERYSET_SAVE_FAILED`
- `CREATE_QUERY`
- `SUBMIT_CUSTOM_QUERY`
- `SEARCHLIST_REQUEST`
- `SEARCHLIST_SUCCESS`
- `SEARCHLIST_FAILED`
- `SEARCH_SAVE_INIT`
- `SEARCH_SAVE_SUCCESS`
- `SEARCH_SAVE_FAILED`
- `SEARCH_DELETE_INIT`
- `SEARCH_DELETED`
- `SEARCH_DELETE_FAILURE`
- `SEARCH_REQUEST`
- `SEARCH_SUCCESS`
- `SEARCH_FAILED`
- `SAVED_SEARCH_EDIT_REQUEST`
- `EDIT_SEARCH_SUCCESS`
- `EDIT_SEARCH_FAILED`
- `SEARCH_UPDATE_SUCCESS`
- `SEARCH_UPDATE_FAILED`
- `UPDATE_EDITABLE_SEARCH_META`
- `SAVED_SEARCH_UPDATE`
- `SEARCH_UPDATE_STALE`
- `CLEAR_USER_LIST`
- `CLEAR_USER`
- `CLEAR_RECENT_SAVED_SEARCH`

### Action creators

#### fetchSearch

Fetch a saved search and get the results

params:

- id {string}

#### fetchSavedSearchForEdit

Fetch a saved search so it can be edited

params:

- id {string}

#### fetchSearches

Get a list of searches

params: (none)

#### fetchSearchesIfNotFetched

Fetch searches if not already loaded (?)

params: (none)

#### fetchQueryset

Execute a saved queryset

params:

- name {string}
- page {number}
- replace {bool}

#### makeQueryFromState

Execute a search from the actual state of the filters

params:

- type {string}
- page {number}
- replace {bool}
- editMode {bool}

#### saveQueryFromState

Save a query from the given state

- queryName
- desc
- tag

#### updateSearch

Update an existing search

params:

- staleSearch {string}

#### deleteSearch

Delete an existing search

params:

- search {object}

#### fetchInitialData

Fetch the initial data required for the create and edit search views

params:

- editMode {bool}

#### clearUserList

Empties the user list

params: (none)

#### clearRecentSavedSearch

Clear the saved search

params: (none)


## Tags

### Action names

- `TAG_REQUEST_STARTED`
- `TAG_REQUEST_SUCCESS`
- `TAG_REQUEST_FAILURE`
- `REQUEST_ALL_TAGS`
- `RECEIVE_ALL_TAGS`
- `ALL_TAGS_REQUEST_ERROR`

### Action creators

#### getTags

Get all tags

params: (none)

#### storeTag

Save a new tag

params:

- tagName {string}
- tagDescription {string}
- index {number}
- oldValue {string}

### deleteTag

Delete a specific tag

params:

- tagName {string}
- tagDescription {string}
- index {number}
