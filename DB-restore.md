## Script
```
namespace :db do

  desc "Dumps the database to backups"
  task :dump => :environment do
      cmd = nil
    #   [IMP] use "-h #{host}" for staging and prod dumps
      with_config do |app, host, db, user|
          cmd = "pg_dump -F c -v #{host} -U #{user} -d #{db} -f #{Rails.root}/db/backups/#{Time.now.strftime("%Y%m%d%H%M%S")}_#{db}.psql"
      end
      puts cmd
      exec cmd
  end

  desc "Restores the database from backups"
  task :restore => :environment do |task,args|
      if true
          cmd = nil
          with_config do |app, host, db, user|
              cmd = "pg_restore -F c -v -c -C -d shaunakdas #{Rails.root}/db/backups/20200225061307_staging_drona_database.psql"
          end
          Rake::Task["db:drop"].invoke
          Rake::Task["db:create"].invoke
          puts cmd
          exec cmd
      else
          puts 'Please pass a date to the task'
      end
  end

  private

  def with_config
      yield Rails.application.class.parent_name.underscore,
      ActiveRecord::Base.connection_config[:host],
      ActiveRecord::Base.connection_config[:database],
      ActiveRecord::Base.connection_config[:username]
  end

end
```
### Application.yml
```
development:
  DATABASE_USERNAME: shaunakdas
  DATABASE_PASSWORD: 
  DATABASE_NAME: shaunakdas
staging:
  DATABASE_USERNAME: drona_user
  DATABASE_PASSWORD: drona_password
  DATABASE_NAME: staging_drona_database
  DATABASE_HOST: drona-instance.chhe44kcexeh.ap-south-1.rds.amazonaws.com
production:
  DATABASE_USERNAME: drona_user
  DATABASE_PASSWORD: drona_password
  DATABASE_NAME: drona_database
  DATABASE_HOST: drona-instance.chhe44kcexeh.ap-south-1.rds.amazonaws.com
```
## Commands
* Run `rake db:dump` command to get exact command to run. Add `-h` before url.
* Change the file name to file created in above command in `db:restore` command
* Run `rake db:restore`
* Change development config to point to database_name from dumped db.
* Run `rake db:migrate` to migrate pending migrations
