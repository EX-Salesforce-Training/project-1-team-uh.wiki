This is the case assignment rule used for assigning the cases based on 5 different criteria in: 
1) (Account: Billing CountryEQUALSUS,USA,United States,United States of America) AND (Account: SLAEQUALSGold,Platinum) AND (Account: TypeCONTAINSCustomer)
2) (Account: Billing CountryEQUALSUS,USA,United States,United States of America) AND (Account: SLAEQUALSSilver,Bronze) AND (Account: TypeCONTAINSCustomer)
3) (Account: Billing CountryNOT EQUAL TOUS,USA,United States,United States of America) AND (Account: SLAEQUALSGold,Platinum) AND (Account: TypeCONTAINSCustomer)
4) (Account: Billing CountryNOT EQUAL TOUS,USA,United States,United States of America) AND (Account: SLAEQUALSSilver,Bronze) AND (Account: TypeCONTAINSCustomer)
5) Account: TypeCONTAINSPartner

All assignments were assigned to the Salesforce Admin due to not having multiple users and being easier to show for presentation.