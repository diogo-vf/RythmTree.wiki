# API with CRUD MongoDB

We have create an method to create, insert, modify or delete object.

# Create a new insertion

`example to get all levels`

In server, create levels.rb in controllers, if not exists, and create class `LevelController`.

Add the specific model of controller with dbElement model: 

```ruby
require_relative "../models/level"
require_relative "../models/dbElement"
```

Create a new method `get_all`, in the method call model with static method `find_all`.
find_all return an array, to convert this to hash use `DBElement.array_to_hash` with param the result of find_all.

example:
```ruby
require_relative "../models/level"
require_relative "../models/dbElement"
class LevelsController
    @@instance = nil
    public
    def self.inst
        return @@instance if @@instance
        @@instance = self.new
    end

    def get_all
        DBElement.array_to_hash Level.find_all
    end
end
``` 

To call the controller, open `actions.rb` in server's root.

Add in `self.on_ws_action` method a new when on the `case action`:
> Don't forget `require_relative`

```ruby
require_relative "controllers/users"
require_relative "controllers/levels"
class WSActions
    public
    def self.on_ws_action(connection, action, data)
        case action
            when "getLevels"
                LevelsController.inst.get_all
        end
    end
end
```

Side client, in `action.js` of scripts files create new async function.
```js
async function getLevels(){
    var result = await sendRequest("getLevels");
}
```

sendRequest is a method we have crate to call the server asynchronously.
the first param is the action defined in `actions.rb` of the server
the second parm is the informations to send to controller

# Examples to use crud

On examples directory of server's root, we have `request_examples.rb` is crud exemples