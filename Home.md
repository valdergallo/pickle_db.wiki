# PickleDB Methods

**PickleDB(file_name, save_protocol=2, debug=False)**: PickleDB default arguments

     > file_name -> cache file path and name
     > save_protocol -> is pickle dump protocol
     > debug  -> print file updates


**PickleDB.clean_cache():** clean data saved in file

**PickleDB.sizeof():** get sizeof data saved


### Debug method with prints

```python
> db = PickleDB("cache.pcl", debug=True)
('Set: ', '_PickleDB__cache', <pickle_db.pickle_db.FileManager object at 0x7f925d55f460>)
('Set: ', '_PickleDB__context', {})
('Set: ', '_PickleDB__context', {})
> db.name
None
> db.name = 'Wayne'
('Set: ', 'name', 'Wayne')
('Save', {'name': 'Wayne'}, <_io.BufferedWriter name='cache.db'>)
> del db.name
('Delete: ', 'name')
('Save', {}, <_io.BufferedWriter name='cache.db'>)
```