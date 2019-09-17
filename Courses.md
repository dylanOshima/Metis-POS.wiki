
## Model:
* `name (required)`: A string representing the name of this course
* `dishes` - A list of dishes that the customer will get when they order this course
    * 'courseName': The name for this course, or set of dishes
    * `defaultIndex': The default index in the `options` array that is selected
    * `optional` - a boolean that represents whether this set of dishes is optional
    * `options` - holds the various choices for that set of dishes. It is an object with properties:
        * `_id` - { type: Schema.ObjectId, required: true},
        * `cost` - { type: Number },
        * `'name` - { type: String }
* `cost` - A _number_ that is the sum of all the default dishes. This is automatically calculated in the `pre('save')` mongoose middleware.
* `markup` - A _number_ that defaults to 0. It represents the earnings made for a dish and the buffer for creativity.
* `retailPrice` - A _number_ that represents the price sold to customers. It is automatically set to `this.cost + this.markup`
* `createdAt` - A `Date` object. Defaults to `Date.now`. It is set when `newSchema.create()` is called.
* `updatedAt` - A `Date` object. Defaults to `Date.now`. It auto updates with every call to update.

## API Endpoints:
### GET Routes
 * /course returns JSON array of all courses
 * /course/:id returns a JSON of the course with the specified `id`

### POST Routes
 * /course Creates a new course, returns a JSON with the ID and other information

### PUT Routes
 * /course/:id Updates the course with the given id.
 * /course/dishes/:id Allows for adding new items to the course. The dishes in these items must have an `id` property. Other information can be added but will be automatically filled by the database.

### DELETE Routes
* /course/delete/:id Removes the course with the given id