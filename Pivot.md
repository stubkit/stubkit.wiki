```
lists: user_id | post_id 
```
```php
class Like extends Pivot
{
   //
}
```
```php
class Post extends Model
{
    public $with = ['liked'];

    public function liked()
    {
        return $this->hasOne(Like::class)->where('user_id', auth()->id());
    }
}
```
Just the auth user's liked posts:
```php
Post::has('liked')->get();
```
The posts not `liked` by the auth user:
```php
Post::doesntHave('liked')->get();
```
Both liked and not liked:
```php
Post::all();
```
Maybe add whereNotNull to avoid any issues:
```php
public function favorited()
{
    return $this->hasOne(Favorite::class)
        ->where('user_id', auth()->id())
        ->whereNotNull('user_id');
}
```