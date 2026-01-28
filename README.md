import React from 'react';
import { View, Text, FlatList, Button } from 'react-native';

const kutular = [
  { id: 1, title: 'Simitçi Ahmet - 10 Simit Kutusu', price: '25 TL', location: 'Kadıköy' },
  { id: 2, title: 'Baklavacı - Tatlı Kutusu', price: '40 TL', location: 'Beşiktaş' },
];

export default function App() {
  return (
    <View style={{flex:1, padding:20}}>
      <Text style={{fontSize:24, fontWeight:'bold'}}>Fazla İyi - Gıdayı Kurtar! 🛒</Text>
      <Text> Yakınında indirimli kutular:</Text>
      <FlatList
        data={kutular}
        keyExtractor={item => item.id.toString()}
        renderItem={({item}) => (
          <View style={{padding:10, borderBottomWidth:1}}>
            <Text>{item.title}</Text>
            <Text>{item.price} - {item.location}</Text>
            <Button title="Sepete Ekle" />
          </View>
        )}
      />
    </View>
  );
}
