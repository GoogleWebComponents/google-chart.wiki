The following are ideas for created a more modular API to the Google Chart functionality.

## Elements

### google-chart

- Properties:
  - type: The type of chart to draw
  - data: A DataTable or DataView to draw
  - view: The result of one or more calls to [DataView.toJSON](https://developers.google.com/chart/interactive/docs/reference#DataView_toJSON)
  - viewTransformer: A function provided with one parameter, a DataView
- Children: google-chart-data
- Listens for: google-chart-data-changed

### google-chart-data

- Properties
  - rows
  - cols
  - data: A DataTable in 2D-Array format.
  - view
  - viewTransformer

### google-chart-dashboard

- Properties: data
- Children
  - google-chart
  - google-chart-control
- Listens for: google-chart-data-changed

### google-chart-control

- Required Parent: google-chart-dashboard
- Properties
  - data
  - filter-index, filter-label
  - min, max
  - state
  - ui

## Examples

### Chart populated with a DataTable

#### Using rows and columns separately

Chart listens for the `data` changed event from the DataTable to update.

```html
<google-chart>
  <google-chart-data-table rows="[[rows]]" cols="[[cols]]"></google-chart-data-table>
</google-chart>
```

#### Using Double-Array DataTable format

```html
<google-chart>
  <google-chart-data-table data="[[data]]"></google-chart-data-table>
</google-chart>
```

#### From URL as JSON

```html
<google-chart>
  <iron-ajax auto url="..." handle-as="json" last-response="{{data}}"></iron-ajax>
  <google-chart-data-table data="[[data]]"></google-chart-data-table>
</google-chart>
```

#### As the result of a Query

Chart listens for the `data` changed event from the Query to update.

```html
<google-chart>
  <google-chart-query url="" query="..."></google-chart-query>
</google-chart>
```

#### Creating a DataView

A DataView transforming function can be invoked to manipulate the data shown (e.g. add calculated columns or filters).

```html
<google-chart>
  <iron-ajax auto url="..." handle-as="json" last-response="{{data}}"></iron-ajax>
  <google-chart-data-table data="[[data]]" view-transformer="_createView"></google-chart-data-table>
</google-chart>
```

### Reusing data via a Dashboard

#### Populating Multiple Charts

The DataTable is drawn via the Dashboard, which will distribute the data to each contained Chart.

```html
<google-chart-dashboard>
  <google-chart-data-table data="[[data]]"></google-chart-data-table>
  <google-chart type="bar"></google-chart>
  <google-chart type="column"></google-chart>
</google-chart>
```

#### Using with a Control

The same will work with a properly configured Control, as well.

```html
<google-chart-dashboard>
  <google-chart-data-table data="[[data]]"></google-chart-data-table>
  <google-chart></google-chart>
  <google-chart-control filter="[[columnName]]"></google-chart-control>
</google-chart>
```
