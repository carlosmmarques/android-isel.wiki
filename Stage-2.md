# Contents:
1. [Expected deliverable](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-2#1-expected-deliverable)
  1. [Functional requirements](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-2#1i-functional-requirements)
  2. [Non-Functional requirements](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-2#1ii-non-functional-requirements)
2. [Changelog for Stage 2.0](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-2#2-changelog-for-stage-20)
3. [How we accomplished this](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-2#3-how-we-accomplished-this)
4. [Sanity Tests](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-2#4-sanity-tests)

---

## 1. Expected deliverable

### 1.i. Functional Requirements
* **Movie Lists** - The application must be able to present a list of movies and relevant details according to the following set of criteria:
 * **Now Playing Movies** - Movies currently in theaters.
 * **Upcoming Movies** - Movies soon to premiere on Theaters.
 * **Most Popular** - Movies that have become popular.
* **Movie Details** - When one item of any of the previous lists is selected, the user is presented with a detailed view of the movie (images and data only, no streaming video is required).
* **[NEW] Follow upcoming movies** - The ability to follow a movie so the user may be notified when it premieres.
* **[NEW] Preferences**
 * **Type of connectivity** - Opt to restrict connection over Wifi only or allow the use of 3G;
 * **Notification** - Enable or disable notifications on whether a Favourite upcoming movie has premiered in theaters;
 * **

### 1.ii. Non-functional Requirements
* ** *[NEW]* Connectivity** - The application must respect user preferences on whether to allow connection over 3G or Wifi Only.
* ** *[NEW]* Local memory based data repository** - The application must provide a memory based repository, so it can reuse previously downloaded and locally stored data, thus optimizing network bandwidth usage.
* **Testing** - Unit testing must cover the previously described functionalities.

## 2. Changelog for Stage 2.0:
TMDbISEL_Tag 2.0 is an Android client for the TMDbISEL API.

ChangeLog:
* **Local Memory-based Repository**: The application now keeps a local copy of recently accessed data in a memory based, globally accessible local repository.
* **Synchronization**: The app uses the Framework's AlarmManager to fire a Synchronization Service to update stale information on the local repository, on a user defined schedule.
* **Control over Connectivity**: Wifi only / 3G.
* **Caching support for images**: Caching support downloaded images.
* **Updated Preferences dialog**:

![Preferences Dialog](https://cloud.githubusercontent.com/assets/5563668/12378950/3b8dd292-bd46-11e5-8007-b902dd5bbc90.PNG)

* **Better Looking List and Detail Page, with swipe support via pager**:

Movie List:

![List](https://cloud.githubusercontent.com/assets/5563668/12378948/3b893e26-bd46-11e5-986a-07ccc71f48ba.PNG)

Movie Detail:

![Movie Detail](https://cloud.githubusercontent.com/assets/5563668/12378946/3b85cf3e-bd46-11e5-8e7d-24f974097d05.PNG)

Swipe motion support:

![Recycler View](https://cloud.githubusercontent.com/assets/5563668/12378947/3b85daec-bd46-11e5-8d6c-5ba348b9840b.PNG)

## 3. How we accomplished this:

### Memory Based Repository:
We have defined an [`IRepository`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/IRepository.java) interface for handling data storage. This model was defined with a versioning mindset: Store Movies, and control the local version number of a movie per type of list (including, but not limited to the "now playing" / "upcoming" / "most popular" criteria).

IRepository entries are of the [`IRepoEntryEntry`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/IRepoEntry.java) type, associating a Movie Instance with it's Synchronization (versioning) State, controlled via the [`IRepoEntrySyncstate`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/IRepoEntrySyncState.java) interface.

Our Memory based implementation, [`TMDbVolatileRepo`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/data/provider/TMDbvolatileRepo/TMDbVolatileRepo.java) allows thread-safe access for creation, retrieval, update and removal of movie instances, with the versioning via the aforementioned `IRepoEntrySyncstate` instance.

### Retrieving info from the TMDB:
We are using the same Retrofit / GSON stack as presented in the previous TAG 1.0.

Main differences, all of the operations regarding connection to the API are handled by `IntentServices`. The main starting point is handled by the `SyncService`, which in turn uses `MoviecollectionRefresherService` for either:

1. Populating the whole repository if no local information can be found, or

2. Obtaining updated information from the repository for stale Movies (any movie with a lower version number/syncstate than the highest is stale by comparison).

### Preferences:
#### Periodic Data Synchronization:
We are using the `AlarmManager` to fire an `IntentService` which will notify the [`AlarmReceiver`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/services/AlarmReceiver.java) instance as per the Android Manifest intent-filter declaration:
```xml
      <receiver
          android:name=".services.AlarmReceiver"
          android:enabled="true">
          <intent-filter>
              <action
                  android:name="AlarmReceiver"/>
          </intent-filter>
      </receiver>
```
and user defined time-based Synchronization preferences, as defined in the main entry point  [`TMDbISELApplication`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/TMDbISELApplication.java):
```java
AlarmManager alarmManager = (AlarmManager) getSystemService(Context.ALARM_SERVICE);
Intent service = new Intent(this, AlarmReceiver.class);
service.setAction("AlarmReceiver");
PendingIntent pIntent = PendingIntent.getBroadcast(this, 0, service, PendingIntent.FLAG_UPDATE_CURRENT);
// TODO: Change duration to the value defined in preferences.
alarmManager.setRepeating(AlarmManager.RTC_WAKEUP, System.currentTimeMillis()+50,
        Preferences.getSyncFrequency(this.getApplicationContext())*60*60*1000,
        pIntent);

```
#### Connectivity:
We have registered a broadcastReceiver -  ([`ConnectionChangedReceiver`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/services/ConnectionChangedReceiver.java)) for connection change notification under the `AndroidManifest.XML` file:
```xml
<receiver
    android:name=".services.ConnectionChangedReceiver"
    android:enabled="true">
    <intent-filter>
        <action
            android:name="android.net.conn.CONNECTIVITY_CHANGE"/>
        <action
            android:name=".sharedPrefs.Wifi"/>
    </intent-filter>
</receiver>
```
which will fire the [`SyncService`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/services/SyncService.java) synchronization `IntentService` upon notification. This means the Application will start synchronizing the moment a connection becomes available, or a restriction to use 3G is lifted.

### Activities:
#### [`MovieListActivity`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/presentation/MovieListActivity.java)
This is the main activity, as declared under the `<application>` tag of the application's `AndroidManifest.xml` file:
```xml
<activity
    android:name=".presentation.MovieListActivity"
    android:label="@string/app_name">
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>
````
`MovieListActivity`'s FrameLayout is a place holder  for the [`MovieListFragment`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/presentation/MovieListFragment.java), which is a retained Fragment and therefore maintains state throughout the reorientation (detach from parent activity/ attach to parent activity). `MovieListFragment` handles updates to the list on the purposely named `updateUI` method:
```java
public void updateUI(){
    updateDataSet();
    mAdapter.notifyDataSetChanged();
}
```

#### [`MoviePagerActivity`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/presentation/MoviePagerActivity.java)
This is the detail View, loading the necessary `MovieFragment` instances for the list upon which the view has been invoked, and adding support for the swipe motion support adding up to an enriched user experience.
This is performed by obtaining the List of items from the Repository and using a `FragmentPagerAdapter` Instance
to generate the respective `MovieFragment` instances:
```java
FragmentManager fm = getSupportFragmentManager();
mAdapter = new FragmentPagerAdapter(fm) {
    @Override
    public Fragment getItem(int position) {
        int movieId = mMovies.get(position).getId();
        return MovieFragment.newInstance(String.valueOf(movieId));
    }

    @Override
    public int getCount() {
        return mMovies.size();
    }
};
mViewPager.setAdapter(mAdapter);

int movieId = args.getInt(MovieFragment.EXTRA_MOVIE_ID);
for(int i = 0; i < mMovies.size(); i++){
    if(mMovies.get(i).getId().equals(movieId)){
        mViewPager.setCurrentItem(i);
        break;
    }
}
```

## 4. Sanity Tests
Sanity tests were created covering usage of the Repository in the [`RepositoryUnitTests`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE2/TMDBISEL/app/src/test/java/pt/isel/pdm/li51n/g4/tmdbisel/RepositoryUnitTests.java) Testcase.
