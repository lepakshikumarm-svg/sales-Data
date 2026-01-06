```python
import pandas as pd
import numpy as np
```


```python
df = pd.read_excel(r"C:\Users\Hp\Downloads\sample_sales_data.xlsx")
df
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order ID</th>
      <th>Order Date</th>
      <th>Customer Name</th>
      <th>Product</th>
      <th>Category</th>
      <th>Region</th>
      <th>Sales Rep</th>
      <th>Quantity</th>
      <th>Unit Price</th>
      <th>Total Sales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>ORD-1001</td>
      <td>2025-03-30</td>
      <td>Customer 1</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Diana</td>
      <td>1</td>
      <td>300</td>
      <td>300</td>
    </tr>
    <tr>
      <th>1</th>
      <td>ORD-1002</td>
      <td>2025-05-18</td>
      <td>Customer 2</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Charlie</td>
      <td>1</td>
      <td>200</td>
      <td>200</td>
    </tr>
    <tr>
      <th>2</th>
      <td>ORD-1003</td>
      <td>2025-02-13</td>
      <td>Customer 3</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Bob</td>
      <td>1</td>
      <td>150</td>
      <td>150</td>
    </tr>
    <tr>
      <th>3</th>
      <td>ORD-1004</td>
      <td>2025-04-15</td>
      <td>Customer 4</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Bob</td>
      <td>4</td>
      <td>600</td>
      <td>2400</td>
    </tr>
    <tr>
      <th>4</th>
      <td>ORD-1005</td>
      <td>2025-05-08</td>
      <td>Customer 5</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Charlie</td>
      <td>5</td>
      <td>600</td>
      <td>3000</td>
    </tr>
    <tr>
      <th>5</th>
      <td>ORD-1006</td>
      <td>2025-06-03</td>
      <td>Customer 6</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Alice</td>
      <td>1</td>
      <td>600</td>
      <td>600</td>
    </tr>
    <tr>
      <th>6</th>
      <td>ORD-1007</td>
      <td>2025-05-29</td>
      <td>Customer 7</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>South</td>
      <td>Bob</td>
      <td>3</td>
      <td>150</td>
      <td>450</td>
    </tr>
    <tr>
      <th>7</th>
      <td>ORD-1008</td>
      <td>2025-01-07</td>
      <td>Customer 8</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Alice</td>
      <td>6</td>
      <td>900</td>
      <td>5400</td>
    </tr>
    <tr>
      <th>8</th>
      <td>ORD-1009</td>
      <td>2025-06-25</td>
      <td>Customer 9</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Alice</td>
      <td>8</td>
      <td>600</td>
      <td>4800</td>
    </tr>
    <tr>
      <th>9</th>
      <td>ORD-1010</td>
      <td>2025-06-17</td>
      <td>Customer 10</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Diana</td>
      <td>1</td>
      <td>300</td>
      <td>300</td>
    </tr>
    <tr>
      <th>10</th>
      <td>ORD-1011</td>
      <td>2025-03-03</td>
      <td>Customer 11</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Bob</td>
      <td>2</td>
      <td>300</td>
      <td>600</td>
    </tr>
    <tr>
      <th>11</th>
      <td>ORD-1012</td>
      <td>2025-04-07</td>
      <td>Customer 12</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Diana</td>
      <td>5</td>
      <td>200</td>
      <td>1000</td>
    </tr>
    <tr>
      <th>12</th>
      <td>ORD-1013</td>
      <td>2025-04-10</td>
      <td>Customer 13</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Bob</td>
      <td>7</td>
      <td>900</td>
      <td>6300</td>
    </tr>
    <tr>
      <th>13</th>
      <td>ORD-1014</td>
      <td>2025-04-04</td>
      <td>Customer 14</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Bob</td>
      <td>6</td>
      <td>200</td>
      <td>1200</td>
    </tr>
    <tr>
      <th>14</th>
      <td>ORD-1015</td>
      <td>2025-06-11</td>
      <td>Customer 15</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>West</td>
      <td>Charlie</td>
      <td>5</td>
      <td>300</td>
      <td>1500</td>
    </tr>
    <tr>
      <th>15</th>
      <td>ORD-1016</td>
      <td>2025-01-02</td>
      <td>Customer 16</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Bob</td>
      <td>7</td>
      <td>900</td>
      <td>6300</td>
    </tr>
    <tr>
      <th>16</th>
      <td>ORD-1017</td>
      <td>2025-05-08</td>
      <td>Customer 17</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Alice</td>
      <td>5</td>
      <td>300</td>
      <td>1500</td>
    </tr>
    <tr>
      <th>17</th>
      <td>ORD-1018</td>
      <td>2025-06-24</td>
      <td>Customer 18</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Diana</td>
      <td>2</td>
      <td>900</td>
      <td>1800</td>
    </tr>
    <tr>
      <th>18</th>
      <td>ORD-1019</td>
      <td>2025-01-25</td>
      <td>Customer 19</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>South</td>
      <td>Charlie</td>
      <td>3</td>
      <td>150</td>
      <td>450</td>
    </tr>
    <tr>
      <th>19</th>
      <td>ORD-1020</td>
      <td>2025-03-16</td>
      <td>Customer 20</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Charlie</td>
      <td>1</td>
      <td>600</td>
      <td>600</td>
    </tr>
    <tr>
      <th>20</th>
      <td>ORD-1021</td>
      <td>2025-01-26</td>
      <td>Customer 21</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Diana</td>
      <td>10</td>
      <td>900</td>
      <td>9000</td>
    </tr>
    <tr>
      <th>21</th>
      <td>ORD-1022</td>
      <td>2025-02-13</td>
      <td>Customer 22</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>South</td>
      <td>Charlie</td>
      <td>10</td>
      <td>150</td>
      <td>1500</td>
    </tr>
    <tr>
      <th>22</th>
      <td>ORD-1023</td>
      <td>2025-02-14</td>
      <td>Customer 23</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>East</td>
      <td>Diana</td>
      <td>3</td>
      <td>150</td>
      <td>450</td>
    </tr>
    <tr>
      <th>23</th>
      <td>ORD-1024</td>
      <td>2025-03-01</td>
      <td>Customer 24</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Alice</td>
      <td>10</td>
      <td>900</td>
      <td>9000</td>
    </tr>
    <tr>
      <th>24</th>
      <td>ORD-1025</td>
      <td>2025-03-30</td>
      <td>Customer 25</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Alice</td>
      <td>9</td>
      <td>600</td>
      <td>5400</td>
    </tr>
    <tr>
      <th>25</th>
      <td>ORD-1026</td>
      <td>2025-03-16</td>
      <td>Customer 26</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>East</td>
      <td>Charlie</td>
      <td>7</td>
      <td>300</td>
      <td>2100</td>
    </tr>
    <tr>
      <th>26</th>
      <td>ORD-1027</td>
      <td>2025-02-27</td>
      <td>Customer 27</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Bob</td>
      <td>8</td>
      <td>150</td>
      <td>1200</td>
    </tr>
    <tr>
      <th>27</th>
      <td>ORD-1028</td>
      <td>2025-01-02</td>
      <td>Customer 28</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Bob</td>
      <td>10</td>
      <td>600</td>
      <td>6000</td>
    </tr>
    <tr>
      <th>28</th>
      <td>ORD-1029</td>
      <td>2025-02-04</td>
      <td>Customer 29</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Charlie</td>
      <td>10</td>
      <td>200</td>
      <td>2000</td>
    </tr>
    <tr>
      <th>29</th>
      <td>ORD-1030</td>
      <td>2025-04-29</td>
      <td>Customer 30</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Charlie</td>
      <td>2</td>
      <td>600</td>
      <td>1200</td>
    </tr>
    <tr>
      <th>30</th>
      <td>ORD-1031</td>
      <td>2025-05-07</td>
      <td>Customer 31</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Alice</td>
      <td>5</td>
      <td>150</td>
      <td>750</td>
    </tr>
    <tr>
      <th>31</th>
      <td>ORD-1032</td>
      <td>2025-01-02</td>
      <td>Customer 32</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Alice</td>
      <td>5</td>
      <td>600</td>
      <td>3000</td>
    </tr>
    <tr>
      <th>32</th>
      <td>ORD-1033</td>
      <td>2025-06-04</td>
      <td>Customer 33</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>East</td>
      <td>Diana</td>
      <td>4</td>
      <td>300</td>
      <td>1200</td>
    </tr>
    <tr>
      <th>33</th>
      <td>ORD-1034</td>
      <td>2025-01-05</td>
      <td>Customer 34</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>South</td>
      <td>Bob</td>
      <td>5</td>
      <td>300</td>
      <td>1500</td>
    </tr>
    <tr>
      <th>34</th>
      <td>ORD-1035</td>
      <td>2025-04-09</td>
      <td>Customer 35</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Alice</td>
      <td>3</td>
      <td>600</td>
      <td>1800</td>
    </tr>
    <tr>
      <th>35</th>
      <td>ORD-1036</td>
      <td>2025-04-20</td>
      <td>Customer 36</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Alice</td>
      <td>3</td>
      <td>600</td>
      <td>1800</td>
    </tr>
    <tr>
      <th>36</th>
      <td>ORD-1037</td>
      <td>2025-06-01</td>
      <td>Customer 37</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Charlie</td>
      <td>4</td>
      <td>200</td>
      <td>800</td>
    </tr>
    <tr>
      <th>37</th>
      <td>ORD-1038</td>
      <td>2025-05-22</td>
      <td>Customer 38</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>East</td>
      <td>Charlie</td>
      <td>4</td>
      <td>300</td>
      <td>1200</td>
    </tr>
    <tr>
      <th>38</th>
      <td>ORD-1039</td>
      <td>2025-03-01</td>
      <td>Customer 39</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>South</td>
      <td>Bob</td>
      <td>2</td>
      <td>300</td>
      <td>600</td>
    </tr>
    <tr>
      <th>39</th>
      <td>ORD-1040</td>
      <td>2025-01-29</td>
      <td>Customer 40</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Alice</td>
      <td>1</td>
      <td>200</td>
      <td>200</td>
    </tr>
    <tr>
      <th>40</th>
      <td>ORD-1041</td>
      <td>2025-01-13</td>
      <td>Customer 41</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Alice</td>
      <td>7</td>
      <td>600</td>
      <td>4200</td>
    </tr>
    <tr>
      <th>41</th>
      <td>ORD-1042</td>
      <td>2025-01-29</td>
      <td>Customer 42</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Alice</td>
      <td>7</td>
      <td>200</td>
      <td>1400</td>
    </tr>
    <tr>
      <th>42</th>
      <td>ORD-1043</td>
      <td>2025-03-26</td>
      <td>Customer 43</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>East</td>
      <td>Alice</td>
      <td>1</td>
      <td>150</td>
      <td>150</td>
    </tr>
    <tr>
      <th>43</th>
      <td>ORD-1044</td>
      <td>2025-05-28</td>
      <td>Customer 44</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Diana</td>
      <td>2</td>
      <td>200</td>
      <td>400</td>
    </tr>
    <tr>
      <th>44</th>
      <td>ORD-1045</td>
      <td>2025-03-02</td>
      <td>Customer 45</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Bob</td>
      <td>9</td>
      <td>200</td>
      <td>1800</td>
    </tr>
    <tr>
      <th>45</th>
      <td>ORD-1046</td>
      <td>2025-03-05</td>
      <td>Customer 46</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Diana</td>
      <td>10</td>
      <td>900</td>
      <td>9000</td>
    </tr>
    <tr>
      <th>46</th>
      <td>ORD-1047</td>
      <td>2025-02-12</td>
      <td>Customer 47</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Diana</td>
      <td>1</td>
      <td>200</td>
      <td>200</td>
    </tr>
    <tr>
      <th>47</th>
      <td>ORD-1048</td>
      <td>2025-04-02</td>
      <td>Customer 48</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>West</td>
      <td>Bob</td>
      <td>10</td>
      <td>300</td>
      <td>3000</td>
    </tr>
    <tr>
      <th>48</th>
      <td>ORD-1049</td>
      <td>2025-04-04</td>
      <td>Customer 49</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Diana</td>
      <td>10</td>
      <td>200</td>
      <td>2000</td>
    </tr>
    <tr>
      <th>49</th>
      <td>ORD-1050</td>
      <td>2025-01-26</td>
      <td>Customer 50</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Diana</td>
      <td>1</td>
      <td>150</td>
      <td>150</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Dataset structure
df.info()

# Summary statistics
df.describe()

```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 50 entries, 0 to 49
    Data columns (total 10 columns):
     #   Column         Non-Null Count  Dtype         
    ---  ------         --------------  -----         
     0   Order ID       50 non-null     object        
     1   Order Date     50 non-null     datetime64[ns]
     2   Customer Name  50 non-null     object        
     3   Product        50 non-null     object        
     4   Category       50 non-null     object        
     5   Region         50 non-null     object        
     6   Sales Rep      50 non-null     object        
     7   Quantity       50 non-null     int64         
     8   Unit Price     50 non-null     int64         
     9   Total Sales    50 non-null     int64         
    dtypes: datetime64[ns](1), int64(3), object(6)
    memory usage: 4.0+ KB





<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order Date</th>
      <th>Quantity</th>
      <th>Unit Price</th>
      <th>Total Sales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>50</td>
      <td>50.000000</td>
      <td>50.00000</td>
      <td>50.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>2025-03-24 08:09:36</td>
      <td>4.940000</td>
      <td>407.00000</td>
      <td>2237.000000</td>
    </tr>
    <tr>
      <th>min</th>
      <td>2025-01-02 00:00:00</td>
      <td>1.000000</td>
      <td>150.00000</td>
      <td>150.000000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2025-02-12 06:00:00</td>
      <td>2.000000</td>
      <td>200.00000</td>
      <td>600.000000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>2025-03-28 00:00:00</td>
      <td>5.000000</td>
      <td>300.00000</td>
      <td>1450.000000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>2025-05-07 18:00:00</td>
      <td>7.000000</td>
      <td>600.00000</td>
      <td>2850.000000</td>
    </tr>
    <tr>
      <th>max</th>
      <td>2025-06-25 00:00:00</td>
      <td>10.000000</td>
      <td>900.00000</td>
      <td>9000.000000</td>
    </tr>
    <tr>
      <th>std</th>
      <td>NaN</td>
      <td>3.197001</td>
      <td>261.08291</td>
      <td>2425.372052</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Replace column names with actual ones from your file
df[['Product', 'Sales Rep', 'Region']].head()

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Product</th>
      <th>Sales Rep</th>
      <th>Region</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Desk</td>
      <td>Diana</td>
      <td>North</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Printer</td>
      <td>Charlie</td>
      <td>West</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Office Chair</td>
      <td>Bob</td>
      <td>North</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Smartphone</td>
      <td>Bob</td>
      <td>East</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Smartphone</td>
      <td>Charlie</td>
      <td>West</td>
    </tr>
  </tbody>
</table>
</div>




```python
high_sales = df[df['Total Sales'] > 5000]
high_sales.head()

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order ID</th>
      <th>Order Date</th>
      <th>Customer Name</th>
      <th>Product</th>
      <th>Category</th>
      <th>Region</th>
      <th>Sales Rep</th>
      <th>Quantity</th>
      <th>Unit Price</th>
      <th>Total Sales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>7</th>
      <td>ORD-1008</td>
      <td>2025-01-07</td>
      <td>Customer 8</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Alice</td>
      <td>6</td>
      <td>900</td>
      <td>5400</td>
    </tr>
    <tr>
      <th>12</th>
      <td>ORD-1013</td>
      <td>2025-04-10</td>
      <td>Customer 13</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Bob</td>
      <td>7</td>
      <td>900</td>
      <td>6300</td>
    </tr>
    <tr>
      <th>15</th>
      <td>ORD-1016</td>
      <td>2025-01-02</td>
      <td>Customer 16</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Bob</td>
      <td>7</td>
      <td>900</td>
      <td>6300</td>
    </tr>
    <tr>
      <th>20</th>
      <td>ORD-1021</td>
      <td>2025-01-26</td>
      <td>Customer 21</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>South</td>
      <td>Diana</td>
      <td>10</td>
      <td>900</td>
      <td>9000</td>
    </tr>
    <tr>
      <th>23</th>
      <td>ORD-1024</td>
      <td>2025-03-01</td>
      <td>Customer 24</td>
      <td>Laptop</td>
      <td>Electronics</td>
      <td>North</td>
      <td>Alice</td>
      <td>10</td>
      <td>900</td>
      <td>9000</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Total sales by region
region_sales = df.groupby('Region')['Total Sales'].sum()
region_sales

```




    Region
    East     33500
    North    25650
    South    27500
    West     25200
    Name: Total Sales, dtype: int64




```python
# Add 10% tax column
df['Tax'] = df['Total Sales'] * 0.10
df.head()

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Order ID</th>
      <th>Order Date</th>
      <th>Customer Name</th>
      <th>Product</th>
      <th>Category</th>
      <th>Region</th>
      <th>Sales Rep</th>
      <th>Quantity</th>
      <th>Unit Price</th>
      <th>Total Sales</th>
      <th>Tax</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>ORD-1001</td>
      <td>2025-03-30</td>
      <td>Customer 1</td>
      <td>Desk</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Diana</td>
      <td>1</td>
      <td>300</td>
      <td>300</td>
      <td>30.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>ORD-1002</td>
      <td>2025-05-18</td>
      <td>Customer 2</td>
      <td>Printer</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Charlie</td>
      <td>1</td>
      <td>200</td>
      <td>200</td>
      <td>20.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>ORD-1003</td>
      <td>2025-02-13</td>
      <td>Customer 3</td>
      <td>Office Chair</td>
      <td>Furniture</td>
      <td>North</td>
      <td>Bob</td>
      <td>1</td>
      <td>150</td>
      <td>150</td>
      <td>15.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>ORD-1004</td>
      <td>2025-04-15</td>
      <td>Customer 4</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>East</td>
      <td>Bob</td>
      <td>4</td>
      <td>600</td>
      <td>2400</td>
      <td>240.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>ORD-1005</td>
      <td>2025-05-08</td>
      <td>Customer 5</td>
      <td>Smartphone</td>
      <td>Electronics</td>
      <td>West</td>
      <td>Charlie</td>
      <td>5</td>
      <td>600</td>
      <td>3000</td>
      <td>300.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Print product names one by one using a loop
for product in df['Product']:
    print(product)

```

    Desk
    Printer
    Office Chair
    Smartphone
    Smartphone
    Smartphone
    Office Chair
    Laptop
    Smartphone
    Desk
    Desk
    Printer
    Laptop
    Printer
    Desk
    Laptop
    Desk
    Laptop
    Office Chair
    Smartphone
    Laptop
    Office Chair
    Office Chair
    Laptop
    Smartphone
    Desk
    Office Chair
    Smartphone
    Printer
    Smartphone
    Office Chair
    Smartphone
    Desk
    Desk
    Smartphone
    Smartphone
    Printer
    Desk
    Desk
    Printer
    Smartphone
    Printer
    Office Chair
    Printer
    Printer
    Laptop
    Printer
    Desk
    Printer
    Office Chair



```python

```
