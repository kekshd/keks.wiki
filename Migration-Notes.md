A. Migration Plan

Rails - Ruby
3.2.19 - 2.1.10
3.2.22 
4.0.13 - 2.2.7
4.1.16 
4.2.9 - 2.3.4
5.0.6 
5.1.3/4 - 2.4.1/2

B. Migrate Procedure
1. Create git branch from previous version
2. Use new gemset
   - add/update .ruby-gemset file
   - rvm gemset list
   - bundle install
3. Chanes rails version and others if necessary (eg ruby, gems)
   - bundle update
4. Fix errors, run tests
5. Commit changes, push
6. Repeat for next version

C. Rails 3.2.19 - Ruby 2.1.10
- compiles out of the box
- specified as Rails3.2.19 in gem but automatically upgraded to Rails3.2.20 by bundler
- started using .ruby-gemset to auto create/use specific gemset (via rvm, have to check if rvm used in production environment)

D. Rails 3.2.22 - Ruby 2.1.10
- does not compile out of the box
- errors with activerecord_lax_includes