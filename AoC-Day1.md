package main

import (
	"fmt"
	"io/ioutil"
	"log"
	"os"
	// "regexp"
	// "strconv"
	"strings"
)

func main() {

	// name := "puzzle1.txt"

	str := []struct{
	  input string
	  output int
	  }{
	  {"one", "1"},
	  {"two", "2"},
	  {"three", "3"},
	  {"four", "4"},
	  {"five", "5"},
	  {"six", "6"},
	  {"seven", "7"},
	  {"eight", "8"},
	  {"nine", "9"},
	}

	// lines := ReadFile(name)
	temp := ConvStr(str)
	fmt.Println(temp)


	// val := GetNumsFromStr(lines)
	// sum := GetSum(val)

	// fmt.Printf("output nums: %s\n", val)
	// fmt.Printf("\nfinal sum: %v\n", sum)
}

// func ReadFile(name string) []string {
// 	f, err := os.Open(name)
// 	if err != nil {
// 		log.Fatal(err)
// 	}
// 	defer f.Close()

// 	byteValue, _ := ioutil.ReadAll(f)
// 	temp := string(byteValue)
// 	lines := strings.Split(temp, "\n")

// 	return lines
// }

func ConvStr(str []struct) {
	for _, s := range str{
		fmt.Println(s.input)
}





// func GetNumsFromStr(lines []string) []string {
// 	output := []string{}
// 	for i, l := range lines {
// 		temp := regexp.MustCompile("[0-9]+")
// 		nums := temp.FindAllString(l, -1)
// 		fmt.Printf("\n%vnums: %s\n", i, nums)

// 		if len(nums) == 1 {
// 			for _, num := range nums {
// 				temp := strings.Split(num, "")
// 				fmt.Printf("num split: %s", num)
// 				duplicateNum := temp[0] + temp[len(temp)-1]
// 				output = append(output, duplicateNum)
// 				continue
// 			}
// 		}
// 		if len(nums) > 1 {
// 			whole := strings.Join(nums, "")
// 			first := string(whole[0])
// 			last := string(whole[len(whole)-1])
// 			final := first + last
// 			output = append(output, final)
// 			continue
// 		}
// 	}
// 	return output
// }

// func GetSum(val []string) int {
// 	sum := 0
// 	for _, v := range val {
// 		conv, _ := strconv.Atoi(v)
// 		sum += conv
// 	}
// 	return sum
// }
