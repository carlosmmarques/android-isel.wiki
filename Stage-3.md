# Contents:
1. [Expected deliverable](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-3#1-expected-deliverable)
  1. [Functional requirements](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-3#1i-functional-requirements)
  2. [Non-Functional requirements](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-3#1ii-non-functional-requirements)
2. [Changelog for Stage 3.0](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-3#2-changelog-for-stage-30)
3. [How we accomplished this](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-3#3-how-we-accomplished-this)


---

## 1. Expected deliverable

### 1.i. Functional Requirements
* **Movie Lists** - The application must be able to present a list of movies and relevant details according to the following set of criteria:
 * **Now Playing Movies** - Movies currently in theaters.
 * **Upcoming Movies** - Movies soon to premiere on Theaters.
 * **Most Popular** - Movies that have become popular.
* **Movie Details** - When one item of any of the previous lists is selected, the user is presented with a detailed view of the movie (images and data only, no streaming video is required).
* **Follow upcoming movies** - The ability to follow a movie so the user may be notified when it premieres.
* **Preferences**
 * **Type of connectivity** - Opt to restrict connection over Wifi only or allow the use of 3G;
 * **Notification** - Enable or disable notifications on whether a Favourite upcoming movie has premiered in theaters;
 * **

### 1.ii. Non-functional Requirements
* **Connectivity** - The application must respect user preferences on whether to allow connection over 3G or Wifi Only.
* **[NEW] Local ContentProvider based data repository** - The application must provide a Persistent data repository, using ContentResolver / ContentProvider so it can reuse previously downloaded and locally stored data, thus optimizing network bandwidth usage.

## 2. Changelog for Stage 3.0:
TMDbISEL_Tag 3.0 is an Android client for the TMDbISEL API.

ChangeLog:
* **Local ContentProvider based Repository**: The application now keeps a local copy of recently accessed data in a Persistent, ContentProvider based repository.
* **Favourites**: The application keeps Favourites as a part of the sharedPreferences container.
* **Numerous BugFixes and User interface optimizations**: Numerous logic bug fixes, code generifying refactoring optimizations, and user interface optimizations, most important being:
 * faster, more responsive user interface, with all long taking operations being executed asynchronously, and resulting actions being triggered as results become available, be it from resolving requests from the API or access to the ContentProvider.
 * a splash screen!!! :) And better feedback with progress indicators:

 ![se3 - splashscreen](https://cloud.githubusercontent.com/assets/5563668/12380899/cfa99fc2-bd75-11e5-84a2-d727372c6e32.PNG)
 * progressive updates on list views, and detail views: items become visible as they become available:

 ![se3 - progressivelistupdate](https://cloud.githubusercontent.com/assets/5563668/12380900/cfa9e00e-bd75-11e5-802a-42c3bc0736dc.PNG)
 * better detail view, with higher resolution backdrops and movie covers, collapsing Sinopse and Review Sections:

 ![se3 - sinopseandreviews](https://cloud.githubusercontent.com/assets/5563668/12380898/cfa96296-bd75-11e5-8426-04cc927a6563.PNG)
 * better landscape mode with visual selection indicator:

 ![se3 - improvedlandscapeview](https://cloud.githubusercontent.com/assets/5563668/12380897/cfa6fcfe-bd75-11e5-9437-5483385760ae.PNG)


## 3. How we accomplished this:

### Reflection Based Database generator
The model classes have been thoroughly annotated in order to be translated into correct field and properties map and used to build the database.

For this purpose we implemented a generic `TableSchema` class, upn which we can call methods for obtaining the table and column definition and building the DDL String queries, e.g.:

```java
/**
 * Data Description Language (DDL) to be used on create DB table
 * @return statement to create DB table
 */
public String getCreateTableDDL() {
    Log.d(TAG, "getCreateTableDDL => " + table);
    StringBuilder queryBuilder = new StringBuilder();
    try {
        Iterable<Field> fields = ReflectionHelper.getFieldsUpTo(type, Object.class);
        queryBuilder.append("CREATE TABLE ").append(table).append(" (");
        queryBuilder.append(getColumnsDDL(fields));
        queryBuilder.append(");");
    } catch (Exception e) {
        Logger.e(e);
    }
    return queryBuilder.toString();
}

```
`TMSbSchema` holds our contract specific, parameterized `TableSchema`. e.g. for `Movie`:
  ```java    
/**
 * Table Movie Schema
 */
public static final TableSchema<Movie> Movies = new TableSchema<>(Movie.class);
```
So we can use the proper `DDL - Data definition language` generator methods to generate the Database, e.g. ([`TMDbDatabaseHelper`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE3/TMDbISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/TMDbDB/TMDbDatabaseHelper.java)):
```java
private void createDb(SQLiteDatabase db) {
    try {
        db.beginTransaction();
        db.execSQL(TMDbSchema.Movies.getCreateTableDDL());
        db.execSQL(TMDbSchema.Reviews.getCreateTableDDL());
        db.execSQL(TMDbSchema.Genre.getCreateTableDDL());

        db.execSQL(TMDbSchema.BelongsToCollection.getCreateTableDDL());
        db.execSQL(TMDbSchema.ProductionCompany.getCreateTableDDL());
        db.execSQL(TMDbSchema.ProductionCountry.getCreateTableDDL());
        db.execSQL(TMDbSchema.SpokenLanguage.getCreateTableDDL());

        db.execSQL(TMDbSchema.SyncState.getCreateTableDDL());

        db.execSQL(TMDbSchema.MGA.getCreateTableDDL());

        db.execSQL(GET_MOVIES_BY_CRITERIA_CREATE_VIEW);

        db.setTransactionSuccessful();
    } finally {
        db.endTransaction();
    }

}
```

### Contract and DBHelper classes
The [`TMDbDBContract`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE3/TMDbISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/TMDbDB/TMDbDBContract.java) class holds the parameters relevant to each operation to be executed using the `contentProvider`, by domain type. e.g. for `Movie`:
```java
public static final class MovieContract {
    /**
     * The content URI for this table.
     */
    public static final Uri CONTENT_URI = Uri.withAppendedPath(TMDbDBContract.CONTENT_URI, "movies");
    /**
     * The content URI for this table.
     */
    public static final Uri CONTENT_URI_BY_CRITERIA = Uri.withAppendedPath(TMDbDBContract.CONTENT_URI, "movieListByCriteria");
    /**
     * The mime type of a directory of items.
     */
    public static final String CONTENT_TYPE = ContentResolver.CURSOR_DIR_BASE_TYPE + "/vnd.pt.isel.pdm.li51n.g4.tmdbisel.movies";
    /**
     * The mime type of a single item.
     */
    public static final String CONTENT_ITEM_TYPE = ContentResolver.CURSOR_ITEM_BASE_TYPE + "/vnd.pt.isel.pdm.li51n.g4.tmdbisel.movies";

    /**
     * The default sort order for queries containing NAME fields.
     */
    public static final String SORT_ORDER_DEFAULT = "title" + " ASC";
}
```
[`TMDbDatabaseHelper`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE3/TMDbISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/TMDbDB/TMDbDatabaseHelper.java) is our `SQLiteOpenHelper` implementation, includes the overriden `onCreate` and `onUpgrade` (drop and create) methods.

### Persistent ContentProvider based Repository:
We have implemented [`TMDbDBRepo`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE3/TMDbISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/TMDbDB/TMDbDBRepo.java), an [`IRepository`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE3/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/IRepository.java)
implementation using `ContentResolver` and [`TMDbDBContract`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE3/TMDbISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/TMDbDB/TMDbDBContract.java) to access content. e.g., to obtain a collection of Movie instances:

```java
/**
 * Get a List of Movies by list Criteria
 *
 * @param criteria
 * @return List of Movies.
 */
@Override
public List<Movie> getMoviesByCriteria(String criteria) {
    List<Movie> result = new ArrayList<>();
    Cursor cursor = mContentResolver.query(
            TMDbDBContract.MovieContract.CONTENT_URI_BY_CRITERIA,
            null,
            null,
            new String[]{String.valueOf(criteria)},
            TMDbDBContract.MovieContract.SORT_ORDER_DEFAULT
    );
    if (cursor != null) {
        Logger.d(TAG, "cursor isn't null, lets get " + cursor.getCount() + " Movies ");
        while (cursor.moveToNext()) {
            Movie movie = new Movie(cursor);
            result.add(movie);
        }
        cursor.close();
    }
    Logger.d(TAG, "Já está!!!!!");
    return result;
}
```

All of the calls to the provider are handled in AsyncTasks.

Notification process is handled using BrocdcastReceivers on the updatable views (Activities / Fragments).
