Core short term goals accomplished. Need to rig + test an api fetch in future session to fully integrate api to client. 

### Short Term Goals:
1. Setting up the API (schema, migrations, etc)
2. basic User + "contact" models 
3. A welcome view in react->display

### Midterm Goals: 
* "There’s a component style that I’d like to try out on this app, the basic contact style that UI that we see ubiquitously on e.g. linkedIn, facebook, twitter, etc." - AR

* "We can go beyond into setting up components for the dashboard view " -Mt

~~~
class CreateContacts < ActiveRecord::Migration[5.2]
  def change
    create_table :contacts do |t|
      t.string :name
      t.string :company
      t.string :info
       t.timestamps
    end
  end
end
~~~