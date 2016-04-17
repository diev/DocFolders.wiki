    cmd
    cd %USERPROFILE%
    dnvm list
    dnvm install 1.0.0-rc1-update1

    cd \Repos\...\src\project
    dnx ef migrations add FirstMigration
    (dnx ef migrations remove)

    dnx ef database update
