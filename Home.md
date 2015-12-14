# OCLazyDataSource

## Purpose

To create an easy-to-use replacement for writing boilerplate code implementing UITableViewDataSource/Delegate protocols.

## Idea

Represent table data source as a sequence of pairs (model, cellFactory).

Sequences are lazy by nature (cells are not evaluated each time sequence is iterated over), and easily composable. Currently the project adds dependency on [NSEnumeratorLinq](https://github.com/k06a/NSEnumeratorLinq), but that could easily be removed by implementing necessary sequence operations.

## Example

Create sample data

`NSArray *section1data = @[@{@"title":@"FBI searches lake in San Bernardino terrorism probe",  
                            @"subtitle":@"An FBI dive team on Thursday searches...",  
                            @"source":@"Los Angeles Times - ‎1 hour ago‎",  
                            @"thumbnail":@"http://www.trbimg.com/img-566af767/turbine/la-2446945-me-1211-sb-folo-2-002-ls-jpg-20151210/750/750x422"},  
                            //...  
                            ];  
NSArray *section2data = @[@"Show more articles...",  
                          @"Subscribe to not miss important updates!"];`

Basic setup, default fixed-height cells

`    id<BCLazyTableViewCellFactory> cellFactory1 = lazyTableViewCellFactoryWithStyle(UITableViewCellStyleSubtitle, @"SimpleCell1");
    cellFactory1.configureBlock = ^(UITableViewCell * _Nonnull cell, NSDictionary * _Nonnull model, UITableView * _Nonnull tableView) {
        cell.textLabel.text = model[@"title"];
        cell.textLabel.textColor = [UIColor colorWithRed:0 green:0 blue:0.5 alpha:1];
        cell.textLabel.font = [UIFont boldSystemFontOfSize:14];
        cell.detailTextLabel.text = model[@"subtitle"];
        cell.detailTextLabel.font = [UIFont systemFontOfSize:9];
    };
    id<BCLazyDataSourceSection> section1 = lazyDataSourceSectionWithEnumerable(section1data, cellFactory1);
    id<BCLazyTableViewCellFactory> cellFactory2 = lazyTableViewCellFactoryWithStyle(UITableViewCellStyleDefault, @"SimpleCell2");
    cellFactory2.configureBlock = ^(UITableViewCell * _Nonnull cell, NSString * _Nonnull model, UITableView * _Nonnull tableView) {
        cell.textLabel.text = model;
        cell.textLabel.textColor = [UIColor blueColor];
        cell.textLabel.font = [UIFont systemFontOfSize:12];
    };
    id<BCLazyDataSourceSection> section2 = lazyDataSourceSectionWithEnumerable(section2data, cellFactory2);
    NSArray *sections = @[section1, section2]; // array (or any enumerable collection) of sections
    [self.dataSource setSource:sections];`



## Disclaimer

This is first draft release and is subject to breaking changes.

## TODO

* Implement variable-height support on iOS7 (by implementing custom cell height measurement callbacks, OR by just assuming cell's view is set up correctly using autolayout constraints, and measuring it internally)
* Add user-interaction callbacks
* Add support for cells editing/reordering
* Add support for UICollectionViewDataSource/Delegate

## Copyright and contributing

You are free to use it.
Please feel free to propose any changes and/or ideas.
