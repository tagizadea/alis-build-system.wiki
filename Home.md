## Welcome to the alis-build-system wiki!

Sample:
`
# 1) COMMENT
# 2) Var declaration. It should end with semicolon
let a;
# Const always need init val
const cnst = 7;
# 3) Data types: Number, String, Object, Bool, Null, Func, NFunc
# Number
a = 5 + 7
# String
let s = 5 * "SALAM " + "Dunya!";
# Object
let obj = {
    acar: "Deyer", ikinci: 5.6
};
# Bool
let b = -6 >= 0;
# Null
let nl = Null;
# Func
# it returns last expr
fn add(a, b){
    a + b
} 
# 4) Nfunc is function that written in c++. All default functions are native functions
system("ls")
print(endl, "VARS: ", a, " ", s, endl, b, " ", obj[acar], " ", obj.ikinci, endl, nl, endl, add(2, 3), endl)

# 5) Conditional exprs
if(b){
    print("Boyuk imis", endl)
}
else if(6 == 0){
    print("Beraber", endl)
}
else{
    print("Hecbiri ona gore de ELSE", endl)
}

# 6) Loop exprs

let i = 5;

while(i > 0){
    print(i, " ")
    i = i - 1
}
`