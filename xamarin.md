# xamarin

start from new MacBook

# install

install xcode from app store, and xamarin studio from xamarin pages.

# helloxamarin

create new xamarin.forms project

## first build

### iOS simulator

error occured

    There was problem parsing the XML in this document
    System.NotSupportedException: Could not parse xml ---> System.Reflection.TargetInovactionException: ....

start xcode

    in the first time, xcode install components.

rebuild in xamarin studio

    iOS simulator started!
    when you exit iOS sim, you shutdown iOS.

### Droid simulator

3 error occured in R.java.

    <identifier> not found ...

update package in helloxamarin.Droid then error was changed.

    Found conflicts between different versions of the same dependent assembly that could not be resolved. ...(MSB3277)
    1: error: Error retrieving parent for item: ....(APT0000) in styles.xml
    ..... many APT0000 errors in styles.xml

delete folders ./.local/shared/Xamarin without zips, but no changes.

install Android SDK Platform(after Android 4.1) and Android SDK Build tool(after 23.0.1), but no changes.

create native Android project. ref. http://tech-tokyobay.manju.tokyo/archives/563

    in the first time, updating packages started.

error occured in R.java( identifer not found )....
