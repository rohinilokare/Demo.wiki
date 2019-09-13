links : http://www.xyzpub.com/en/ruby-on-rails/3.2/queries.html
<pre>
rohini@rohini:~/.ssh$ ruby -v
ruby 2.4.0p0 (2016-12-24 revision 57164) [x86_64-linux]
rohini@rohini:~/.ssh$ rails -v
Rails 5.2.3
rohini@rohini:~/.ssh$ nodejs -v
v12.9.0
rohini@rohini:~/.ssh$ 
</pre>

<pre>
install ruby
 rvm install 2.3.0 --autolibs=disable

Ruby and “You must recompile Ruby with OpenSSL support or change the sources in your Gemfile”

https://stackoverflow.com/questions/15212104/ruby-and-you-must-recompile-ruby-with-openssl-support-or-change-the-sources-in
</pre>

<pre>
install yarn 
https://stackoverflow.com/questions/46013544/yarn-install-command-error-no-such-file-or-directory-install?answertab=votes#tab-top
</pre>

<pre>
install mongo db
https://stackoverflow.com/questions/51417708/unable-to-install-mongodb-properly-on-ubuntu-18-04-lts?rq=1
</pre>

**Find out latest release branch**
<pre>
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ ./garam
-bash: ./garam: Permission denied
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ chmod 755 ./garam
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ ./garam
Running git fetch ...
remote: Enumerating objects: 13, done.
remote: Counting objects: 100% (13/13), done.
remote: Compressing objects: 100% (13/13), done.
remote: Total 13 (delta 0), reused 1 (delta 0), pack-reused 0
Unpacking objects: 100% (13/13), done.
From github.com:Treeni/treeni-data-management
   c50d4d567..f4965bcf6  tcl/stage  -> origin/tcl/stage

Latest release: 3.5.1

</pre>

##  1st :  Not Authorized to do this action
rails c
links : https://www.learneroo.com/modules/137/nodes/767

required gem : https://github.com/varvet/pundit

`apladb 'localhost'`

Query:*********
console > User.create(name: 'don', email: 'don@gmaill.com', password: 'test', password_confirmation: 'test')


AccessRule.create("additional_conditions": ["create_permission?"] , "entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")

AccessRule.create("additional_conditions": ["create_permission?"] , "entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")

<pre>
AccessRule.create("entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")
</pre>


<pre>
AccessRule.where(:action=>"create",:entity=>"analytic_user_permission")

AccessRule.where(:action=>"create",:entity=>"analytic_user_permission").count

User.where(:_id=>"5cac9cba098f6b345100002c").first.user_roles.to_a

User.find('5cac9cba098f6b345100002c').user_roles.count

User.find('5cac9cba098f6b345100002c').user_roles.to_a

**find particular column records where user_id **

ap User.find('5c8a261fefb3a077a500000d').user_role_ids

UserRole.where(:name=>"Regional Head").pluck(:_id)

Indicator.where(:_id => "5cfa0bc7098f6b2c9b000a74").first.workflow
</pre>

### how to start rails console on server
<pre>
cd /var/www/data-management/current
bundle exec rails c
</pre>

****Only for tatacommunication--another way::
cd tata-data-management
azureuser@delta:/var/www/tata-data-management$ cd current

<pre>
azureuser@delta:/var/www/tata-data-management/current$ bundle exec rails c
</pre>

`apladb 'tatacommunications'`

 apladb 'tatacommunications'
/datadrive/tata-data-management/releases/20190812055740/lib/authorization/client_module.rb:300: warning: duplicated key at line 302 ignored: :data_entry_status
Switched to tatacommunications_resustain_io.
db: tatacommunications_resustain_io
nil
irb(main):002:0> UserRole.find
nil
irb(main):003:0> UserRole.find()
nil
irb(main):004:0> UserRole.find('5c8a261fefb3a077a500000b')
#<UserRole:0x0055e6366d6858> {
           :_id => BSON::ObjectId('5c8a261fefb3a077a500000b'),
     :client_id => BSON::ObjectId('5c8a261eefb3a077a5000000'),
    :created_at => 2019-03-14 09:59:59 UTC,
          :name => "Customer Admin",
     :role_type => "custom",
    :updated_at => 2019-03-14 09:59:59 UTC
}
irb(main):005:0> AccessRule.create("entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")
#<AccessRule:0x0055e636502ba8> {
                      :_id => BSON::ObjectId('5d5cf1efefb3a0fbe2000000'),
                   :action => "create",
    :additional_conditions => [],
                :client_id => BSON::ObjectId('5c8a261eefb3a077a5000000'),
               :created_at => 2019-08-21 07:25:35 UTC,
                   :entity => "analytic_user_permission",
               :updated_at => 2019-08-21 07:25:35 UTC,
             :user_role_id => BSON::ObjectId('5c8a261fefb3a077a500000b')
}
irb(main):006:0> 


##  2nd : update UserRole "Line Manager" to "Incident Reporter"

`UserRole.where(:name=>"Line Manager").update(:name => "Incident Reporter")`

##  3rd Add new User Role "Regional Spoc"

solved by omkar
<pre>
user_role = UserRole.find_or_create_by(name: 'Regional Spoc', role_type: 'custom')
user_role_id = user_role.id
Scopes = [
    {
        entity: "sustainability_indicator",
        method: "assigned_to_user",
        user_role_id: user_role_id,
        additional_parameters: ['assigned_indicator_ids']
    },
    {
      entity: "incident_record",
      method: "indicator_and_users_related",
      user_role_id: user_role_id,
      additional_parameters: ['indicator_id','user_id']
    },
    {
      entity: "indicator",
      method: "assigned_to_user",
      user_role_id: user_role_id,
      additional_parameters: ['assigned_indicator_ids']
    },
     {
      entity: "indicator_record",
      method: "indicator_and_locations_related",
      user_role_id: user_role_id,
      additional_parameters: ['indicator_id','org_node_and_children_ids']
    }
]

Scopes.each do |item|
    AccessScope.find_or_create_by(
                                  :entity => item[:entity],
                                  :method => item[:method],
                                  :user_role_id => item[:user_role_id],
                                  :additional_parameters => item[:additional_parameters]
                                )
end


Rules = [
  {
    entity: "action_management",
    action: "index",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "analytic",
    action: "index",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "indicator_record",
    action: "index",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "indicator_record",
    action: "create",
    user_role_id: user_role_id,
    condition: ['manual_data_capturing?','current_user_has_data_entry_access?']

  },
  {
    entity: "indicator_record",
    action: "edit",
    user_role_id: user_role_id,
    condition: ['manual_data_capturing?','current_user_has_data_entry_access?']
  },
  {
    entity: "indicator_record",
    action: "update",
    user_role_id: user_role_id,
    condition: ['manual_data_capturing?','current_user_has_data_entry_access?']

  },
  {
    entity: "indicator_record",
    action: "show",
    user_role_id: user_role_id,
    condition: ['manual_data_capturing?']

  },
  {
    entity: "data_entry_status",
    action: "index",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "data_entry_status",
    action: "export_excel",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "incident_record",
    action: "index",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "indicator_record",
    action: "bulk_update_state",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "indicator_record",
    action: "bulk_upload",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "report",
    action: "index",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "report",
    action: "create",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "report",
    action: "update",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "report",
    action: "destroy",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "report",
    action: "show",
    user_role_id: user_role_id,
    condition: []
  },
  {
    entity: "report",
    action: "indicator_reports",
    user_role_id: user_role_id,
    condition: []
  },
]

Rules.each do |item|
  AccessRule.find_or_create_by(
                                :entity => item[:entity],
                                :action => item[:action],
                                :user_role_id => item[:user_role_id],
                                :additional_conditions => item[:condition]
                              )
end
</pre>

Regional Spoc

AccessRule

field :entity, type: String
field :action, type: String
field :additional_conditions, type: Array, default: []

step 1 : create new role in UserRole

`UserRole.create("role_type": "custom", "name": "Regional Spoc")`

Regional spoc id = 5d5d09a3bc72ac209e000001
Regional Head id = 5cac9e3e098f6b3d5a000023

user_role = UserRole.where(:name=>"Regional Spoc")
5cac9e3e098f6b3d5a000023

standard code :
<pre>
user_role = UserRole.find_or_create_by(name: 'Regional Spoc', role_type: 'custom')
user_role_id = user_role.id
scope = AccessScope.where(:user_role_id=>"5cac9e3e098f6b3d5a000023").to_a
scope.each do |item|
    AccessScope.find_or_create_by(
                                  :entity => item[:entity],
                                  :method => item[:method],
                                  :user_role_id => item[:user_role_id],
                                  :additional_parameters => item[:additional_parameters]
                                )
end
</pre>

## 4. Remove edit access_rule for ...Regional Head ,Regional Spoc ,PAN india Spoc,PAN India Business...

`irb(main):002:0> apladb 'training-tatacommunications'`

Switched to training-tatacommunications_resustain_io.
db: training_tatacommunications_resustain_io
nil

**Regional Head **
<pre>irb(main):003:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a000023").to_a</pre>
[
    [0] #<AccessRule:0x00557d0dd6e540> {
                          :_id => BSON::ObjectId('5cfa81aa098f6b4d1e000101'),
                       :action => "edit",
        :additional_conditions => [
            [0] "manual_data_capturing?",
            [1] "current_user_has_data_entry_access?"
        ],
                    :client_id => BSON::ObjectId('5c8a261eefb3a077a5000000'),
                   :created_at => 2019-06-07 15:24:26 UTC,
                       :entity => "indicator_record",
                   :updated_at => 2019-06-07 15:24:26 UTC,
                 :user_role_id => BSON::ObjectId('5cac9e3e098f6b3d5a000023')
    }
]

<pre>
irb(main):004:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a000023").destroy
1
irb(main):005:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a000023").to_a
[]
</pre>

**Regional Spoc**
<pre>
irb(main):006:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5d5d1a74efb3a0484d000000").to_a
</pre>
[
    [0] #<AccessRule:0x00557d10fe4ec0> {
                          :_id => BSON::ObjectId('5d5d1a83efb3a0484d000012'),
                       :action => "edit",
        :additional_conditions => [
            [0] "manual_data_capturing?",
            [1] "current_user_has_data_entry_access?"
        ],
                    :client_id => BSON::ObjectId('5c8a261eefb3a077a5000000'),
                   :created_at => 2019-08-21 10:18:43 UTC,
                       :entity => "indicator_record",
                   :updated_at => 2019-08-21 10:18:43 UTC,
                 :user_role_id => BSON::ObjectId('5d5d1a74efb3a0484d000000')
    }
]

<pre>
irb(main):007:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5d5d1a74efb3a0484d000000").destroy
1
irb(main):008:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5d5d1a74efb3a0484d000000").to_a
[]

</pre>

**PAN India Businnes...**
<pre>
irb(main):009:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a00001d").to_a
</pre>
[
    [0] #<AccessRule:0x00557d10e7d1b8> {
                          :_id => BSON::ObjectId('5cfa8198098f6b4d1e0000b9'),
                       :action => "edit",
        :additional_conditions => [
            [0] "manual_data_capturing?",
            [1] "current_user_has_data_entry_access?"
        ],
                    :client_id => BSON::ObjectId('5c8a261eefb3a077a5000000'),
                   :created_at => 2019-06-07 15:24:08 UTC,
                       :entity => "indicator_record",
                   :updated_at => 2019-06-07 15:24:08 UTC,
                 :user_role_id => BSON::ObjectId('5cac9e3e098f6b3d5a00001d')
    },
    [1] #<AccessRule:0x00557d10e7d168> {
                          :_id => BSON::ObjectId('5d08cd0befb3a0706b00000e'),
                       :action => "edit",
        :additional_conditions => [
            [0] "manual_data_capturing?"
        ],
                    :client_id => BSON::ObjectId('5c8a261eefb3a077a5000000'),
                   :created_at => 2019-06-18 11:37:47 UTC,
                       :entity => "indicator_record",
                   :updated_at => 2019-06-18 11:37:47 UTC,
                 :user_role_id => BSON::ObjectId('5cac9e3e098f6b3d5a00001d')
    }
]

<pre>
irb(main):010:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a00001d").destroy
2
irb(main):011:0> AccessRule.where(:entity=>"indicator_record",:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a00001d").to_a
[]
</pre>

**PAN India Spoc** 
<pre>
irb(main):013:0* AccessRule.where(:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a000025").to_a
[]
irb(main):014:0> AccessRule.where(:action=>"edit",:user_role_id=>"5cac9e3e098f6b3d5a000025").count
0
irb(main):015:0> 
</pre>


## 5 change workflow id
<pre>
Electricity Consumption- Electricity Board	
indicator_id :5c8b420aefb3a01f2f00020c
workflow id : 
Indicator.where(:_id=> "5c8b420aefb3a01f2f00020c").update(:workflow_id => "5d5e7547efb3a07fc000009c")

Electricity Consumption- DG Sets
indicator_id 5c8b5153efb3a0457d0002c3
Indicator.where(:_id=> "5c8b5153efb3a0457d0002c3").update(:workflow_id => "5d5e7547efb3a07fc000009c")

Electricity Consumption- Renewable Source	
indicator_id  5c8f2f76efb3a03374000287
Indicator.where(:_id=> "5c8f2f76efb3a03374000287").update(:workflow_id => "5d5e7547efb3a07fc000009c")

Electricity Consumption- DG Sets for MAN & NL	
indicator_id	5c9b2606efb3a0b55e000910
Indicator.where(:_id=> "5c9b2606efb3a0b55e000910").update(:workflow_id => "5d5e7547efb3a07fc000009c")


Electricity Consumption- Electricity Board fo	
indicator_id	5c9b3535efb3a0b55e0017f5
Indicator.where(:_id=> "5c9b3535efb3a0b55e0017f5").update(:workflow_id => "5d5e7547efb3a07fc000009c")


Environment MIS workflow
workflow_id 5c8b351fefb3a0236000000f

Energy MIS Workflow
workflow_id 5d5e7547efb3a07fc000009c

</pre>

## 6. change key name in indicator attribute
<pre>
ids = ["5c8b420aefb3a01f2f00020c","5c8b5153efb3a0457d0002c3","5c8f2f76efb3a03374000287","5c9b2606efb3a0b55e000910","5c9b3535efb3a0b55e0017f5"]

ids.each do |id|
	IndicatorAttribute.where(:indicator_id=> id,:label=> "TCL Consumption").update(:name => "tcl_consumption")
end


ids = ["5c8b420aefb3a01f2f00020c","5c8b5153efb3a0457d0002c3","5c8f2f76efb3a03374000287","5c9b2606efb3a0b55e000910","5c9b3535efb3a0b55e0017f5"]

ids.each do |id|
	IndicatorAttribute.where(:indicator_id=> id,:label=> "TCL Amount").update(:name => "tcl_amount")
end


IndicatorAttribute.where(:indicator_id=> "5c8f2f76efb3a03374000287",:label=> "Capacity").update(:name => "capacity")
</pre>

<pre>
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git branch
  enhancement/audit
* feture/auto-multiselect
  master
  release/3.5.1
  tcl/prod
  tcl/stage
  tcl/uat-audit-23
  tcl/uat-audit-28
  tcl/uat-enhancements
  test

rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git checkout -b enhancment/audit/assign_action
Switched to a new branch 'enhancment/audit/assign_action'
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git stash apply
On branch enhancment/audit/assign_action
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   app/assets/javascripts/angular-app/common/directives/audit_user_accesses_directive.js
	modified:   app/assets/javascripts/angular-app/common/templates/audit_user_accesses.html

no changes added to commit (use "git add" and/or "git commit -a")
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git push origin enhancment/audit/assign_action 
Total 0 (delta 0), reused 0 (delta 0)
remote: 
remote: Create a pull request for 'enhancment/audit/assign_action' on GitHub by visiting:
remote:      https://github.com/Treeni/treeni-data-management/pull/new/enhancment/audit/assign_action
remote: 
To github.com:Treeni/treeni-data-management.git
 * [new branch]          enhancment/audit/assign_action -> enhancment/audit/assign_action
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git add .
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git commit -m "Enhancment :: Audit :: Select Audit Team"
[enhancment/audit/assign_action d3c87633a] Enhancment :: Audit :: Select Audit Team
 2 files changed, 24 insertions(+), 4 deletions(-)
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ git push origin enhancment/audit/assign_action 
Counting objects: 11, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (11/11), done.
Writing objects: 100% (11/11), 1.11 KiB | 1.11 MiB/s, done.
Total 11 (delta 10), reused 0 (delta 0)
remote: Resolving deltas: 100% (10/10), completed with 10 local objects.
To github.com:Treeni/treeni-data-management.git
   d37c12744..d3c87633a  enhancment/audit/assign_action -> enhancment/audit/assign_action
rohini@rohini-Inspiron-15-3567:~/OfficeProject/treeni-data-management$ 
</pre>