***BUTTON CLICK***
```
procedure TForm1.Button1Click(Sender: TObject);
var
  text : String;
  info : Pchar;
begin
  info := Pchar('ninja');
  text := StrPas(info);
  showMessage('your text is : ' + text);
end;

end.
```