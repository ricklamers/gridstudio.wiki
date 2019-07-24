Welcome to Grid's documentation. Here you can find:

*  [Getting started](getting-started)
*  An [introduction](#introduction) to Grid
*  A list of [supported functions](Supported-functions)

![icons8-slack-48](https://scontent-ams4-1.xx.fbcdn.net/v/t1.0-9/54518326_2101902626573999_5040021534899437568_o.png?_nc_cat=104&_nc_oc=AQl1E1Up3Oisrf0cIit8VJpMMMBHn62k1yx2nDz6_ZHZAOx1m-zRKc1zZY3WQj1ksTs&_nc_ht=scontent-ams4-1.xx&oh=622670aa9c6d951ecd2efdbad8ab0dd8&oe=5DA32600| width=100) Looking to join our Slack community? Sign up [here](https://join.slack.com/t/grid-community/shared_invite/enQtNDA2OTkyMTg0OTI5LTE5OThjZDE3NWZjYTllMDIxMDQzYTRlNDhlOGRiMTY0MjQ5ZmEzOTQ2YTEwNDI3MzFiMmFiYzVmMTk1ZmIyMGM).

### Word of caution
Grid is currently in Alpha. This means that **you should expect bugs, crashes and no security guarantees**. Data you upload to Grid is stored on the server which currently does not guarantee isolation from other users. All data uploaded is in theory isolated to your Docker environment and inaccesible by other users, however, at this time bugs in the implementation could mean that other users are able to access your data. Use of the Alpha version of Grid is at your own descretion.

## <a name="introduction"></a>Introduction
Grid is a cloud based data science tool that combines a spreadsheet view with a Python scripting environment. It lets you explore, manipulate and analyze your data directly in the browser.

The essential idea is combining the power of Python scripting and spreadsheet functions. In Grid, it is possible to define your own spreadsheet functions like `=MYCUSTOMFUNC(A1)`. 

Furthermore, in Python you can easily read from and write to the different sheets in your workspace. Simply write:

`df = sheet("A1:D10")` to get a Pandas dataframe of the data currently in your sheet.

Similarly you can easily write back the dataframe like so:

`sheet("A", df)`

If you first manipulate your dataframe a little, it will add this new data to the sheet. For example:

`df['new_column'] = df[0] + df[1]`

Will add a new column and will appear in the E1:E10 position in your sheet. 

Combining Python and spreadsheets requires some getting used to, but once you get the hang of it you can do powerful things such as directly quering an SQL database and using the results in your interactive spreadsheet:

`sheet("A", pd.read_sql('SELECT * FROM orders', connection))`
