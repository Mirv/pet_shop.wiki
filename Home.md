Welcome to the pet_shop wiki!

Pre - Steps

- [x] Gemfile setup
- [x] .env file setup user/pass
- [x] Postgres setup, user/pass env vars in `database.yaml`
- [x] .gitignore echo `.gitignore >> .env`
- [x] install simple_form config with generator
- [x] rails db:migrate

App creation

- [x] `rails g scaffold PetCategories name:string description:text`
  - [x] `rails g scaffold LocationTypes name:string description:text`
  - [x] add column to location table, to reference `belongs_to`
  - [x] add `belongs_to` to model of location
- [x] `rails g scaffold Location name:string xcoordinate:float ycoordinate:float`
- [x] `rails g scaffold Pets name:string description:text pet_categories:references location:references`
- [x] `rails g scaffold User name:string 
- [x] haml converter
- [x] remove delete actions from pets/pet_categories/locations controllers
- [x] tweak default route to pets

Security / Identity

- [x] install devise in gem file
- [x] `rails generate devise:install`
- [x] ` config.action_mailer.default_url_options = { host: 'localhost', port: 3000 } `
- [x] `rails generate devise User`
- [x] install pundit in gem file
- [x] run pundit generator
- [x] setup up private method for admin/mod/record owner
- [x] apply must be current user to new method
- [x] add column for user_id to pet for ownership
- [ ] we are not allowing categories to be remove
- [x] apply adminModRecord to new & create or just create?
- [ ] scope for showing only visible & available pets
- [ ] page page/view for history of all unvailable versus sold pets 
- [x] default landing page set to avoid looping errors when rebroadcasting error after rescue


Layout

- [ ] menu layout
- [ ] include in `views/layout/application`
- [x] remove delete options from pets, pet locations, pet types
- [x] add site wide title to pages
- [ ] bootstrap theme?

Users

- User is the in devise login stuff.  
  - Later, buyer is self referencing table which owns an order
    - Cart is one to one with Buyer/User?

